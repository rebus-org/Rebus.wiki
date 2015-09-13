"Routing" is what happens when Rebus, based on some logic that you configure somehow, decide where to send your message.

You don't have to configure anything in order to route messages - you can do it manually like so:

    await bus.SendLocal(someMessage);

in order to send a message directly to yourself, or

    await bus.Advanced.Routing.Send("another.queue", someMessage);

to send a message to `another.queue`. In some cases, this can be fine, but as the size of your system grows, explicitly routing messages is NOT the preferred way. This is mainly due to two facts:

1. Hardcoding message destinations makes your system unflexible.
1. Your application should not care about these things - routing should be implemented by the bus.

(although `bus.SendLocal` might still make a lot of sense if the sent message is "private" to the endpoint and thus is only used internally)

## How do you use the bus to route things?

The most basic routing mechanism in Rebus is based on "topics", where a topic is just a string, like so: `"great topic"`.

On top of this mechanism, Rebus enables you to route your messages _based on their type_, which has proven to be such a useful and pervasive model that it's the default routing mechanism, and is most prominently exposed in the API.

In order to configure the type-based routing, you use the `Routing` part of the configurer, like so:

    Configure.With(...)
        .(...)
        .Routing(r => r.TypeBased())
        .(...);

The `TypeBased` configuration extension above can then be built upon with more extension methods, e.g. like so:

    r.TypeBased()
        .Map<SomeMessage>("owner.of.SomeMessage")

in order to declare that _the owner of `SomeMessage` is the endpoint receiving messages from `owner.of.SomeMessage`.

### Two operations
