Implementing publish/subscribe with Rebus is pretty easy, but the configuration has a few caveats that you need to be aware of depending on your choice of technology.

Generally, transports can be divided into

1. those that DO support pub/sub natively, and
1. those that DO NOT support pub/sub natively



## Transports WITH native pub/sub support

With Rebus, transports with native pub/sub support insert themselves as [[ISubscriptionStorage]] implementations in addition to the usual [[ITransport]]. This means that the transport gets to handle subscribe/unsubscribe requests and can manage subscriptions accordingly.

For example, with RabbitMQ, a call to `await bus.Subscribe<SomeMessage>()` will immediately bind the topic `SomeNamespae.SomeMessage, SomeAssembly` to the subscriber's input queue, and this will naturally be the topic that the publisher will publish messages to when it does an `await bus.Publish(new SomeMessage(...))`.

## Transports WITHOUT native pub/sub support