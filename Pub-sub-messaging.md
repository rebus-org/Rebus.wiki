Implementing publish/subscribe with Rebus is pretty easy, but the configuration has a few caveats that you need to be aware of depending on your choice of technology.

Generally, transports can be divided into

1. those that DO support pub/sub natively, and
1. those that DO NOT support pub/sub natively


## Transports WITH native pub/sub support

With Rebus, transports with native pub/sub support insert themselves as [[ISubscriptionStorage]] implementations in addition to the usual [[ITransport]]. This means that the transport gets to handle subscribe/unsubscribe requests and can manage subscriptions accordingly.

This also means that _you need not configure owners for events_, because subscriptions can be manages at the transport level. There is simply no need for a subscriber to know beforehand who is going to publish a given event type, because anyone can publish any event, and the transport takes care of distributing it to whoever subscribed.

For example, with **RabbitMQ**, a call to `await bus.Subscribe<SomeEvent>()` will immediately bind the topic `SomeNamespace.SomeEvent, SomeAssembly` to the subscriber's input queue, and this will naturally be the topic that the publisher will publish messages to when it does an `await bus.Publish(new SomeEvent(...))`.

Similarly, with **Azure Service Bus**, subscriptions are established by ensuring that an appropriate topic exists, and then a subscriber will create a subscription that forwards messages to its input queue by setting the `ForwardTo` property of the subscription. With the `SomeEvent` event mentioned above, a topic named `somenamespace_someevent__someassembly` would be created (Azure Service Bus has case-insensitive topic and does not support `.`, `+`, `´` and other characters that can occur in .NET type names), and then a subscription for the subscriber with input queue `subscriber1` would be created with the name `subscriber1`.

## Transports WITHOUT native pub/sub support