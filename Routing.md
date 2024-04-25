"Routing" is what happens when Rebus, based on some logic that you configure somehow, decide where to send your message.

You don't HAVE to configure anything in order to send messages - you can specify their destination manually, like so:

```csharp
await bus.SendLocal(someMessage);
```

in order to send a message directly to yourself, or

```csharp
await bus.Advanced.Routing.Send("another.queue", someMessage);
```

to send a message to `another.queue`. In some cases, this can be fine, but as the size of your system grows, explicitly routing messages is NOT the preferred way. This is mainly due to two facts:

1. Hardcoding message destinations makes your system unflexible.
1. Your application should not care about these things - routing should be implemented by the bus.

(although `bus.SendLocal` might still make a lot of sense if the sent message is "private" to the endpoint and thus is only used internally)

Therefore, Rebus has an extra level of indirection that helps you route messages by adding some configuration in the form of "endpoint mappings".

## How do you use the bus to route things?

The most basic routing mechanism in Rebus is based on "topics", where a topic is just a string, like so: `"great topic"`. This is pretty low level and can be pretty useful in itself, but it is a little bit rough around the edges.

On top of this mechanism, Rebus enables you to route your messages _based on their type_, which has proven to be such a useful model that it's the default routing mechanism, and is the one most prominently exposed in the API.

In order to configure the type-based routing, you use the `Routing` part of the configurer, like so:

```csharp
services.AddRebus(
    configure => configure
        .(...)
        .Routing(r => r.TypeBased())
        .(...)
);
```

The `TypeBased()` configuration extension above can then be fluently built upon with more extension methods, e.g. like so:

```csharp
r.TypeBased()
    .Map<SomeMessage>("owner.of.SomeMessage")
```

in order to declare that _the owner of `SomeMessage` is the endpoint receiving messages from the `owner.of.SomeMessage` queue_, or

```csharp
r.TypeBased()
    .MapAssemblyOf<SomeMessage>("owner.of.SomeMessage")
```

in order to declare that _all message types from the assembly containing `SomeMessage` are owned by `owner.of.SomeMessage`_.

### So how does Rebus make use of the endpoint mappings in different scenarios?

When you

```csharp
await bus.Send(commandMessage);
```

Rebus will

* look through its endpoint mappings to find the queue name of the owner of the type `Messages.CommandMessage, Messages`, e.g. something like `command-processor`
* send the message to the `command-processor` queue

When you

```csharp
await bus.Subscribe<EventMessage>();
```

Rebus will 

* generate a topic string out of the `EventMessage` type, e.g. something like `Messages.EventMessage, Messages`
* look through its endpoint mappings to find the queue name of the owner of `Messages.EventMessage, Messages`, e.g. something like `event-publisher`(*)
* send a `SubscribeRequest` to the `event-publisher` queue
* (the Rebus endpoint behind `event-publisher` will intercept the message and store the sender's input queue name as a subscriber of the topic `Messages.EventMessage, Messages` in its subscription storage)

When you

```csharp
await bus.Publish(eventMessage);
```

Rebus will

* generate a topic string out of `eventMessage`'s type, e.g. something like `Messages.EventMessage, Messages`
* look into its subscription storage and find the queue names of those, who subscribed to the topic `Messages.EventMessage, Messages`(*)
* send `eventMessage` to each queue found in the subscription storage

---
(*) If you're using a transport with native support for publish/subscribe messaging (e.g. like Azure Service Bus or RabbitMQ), then Rebus will NOT send a `SubscribeRequest` – instead it will simply *bind* the relevant topic to the subscriber's input queue.
---

### What is this thing about "owning" a message type?

Messages can usually be said to be owned by an endpoint somewhere. 

If the message type is a request or a reply, the owner would be the server that is capable of handling that request and sending back that reply.

If the message type is an event, the owner would be the publisher publishing that event.

