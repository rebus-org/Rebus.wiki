`IStoreSubscriptions` is Rebus' subscription storage abstraction that provides the ability for a publisher to persistently store subscriptions.

When a subscriber wants to subscribe to a specific event type, the subscriber will do a

    bus.Subscribe<SomethingInterestingHappened>();

which will make Rebus send a subscription request to the owner of the given event type. When the owner - who, in this case is a publisher - receives the request, the subscription must be saved somewhere. This is where the subscription storage comes in, basically just allowing a publisher to store a set of `(eventType, subscriberInputQueueAddress)` tuples.

When the publisher then publishes a `SomethingInterestingHappened`, the subscription storage will be used to look up a list of endpoints to whom the published message will be sent.

## Current implementations

Out of the box, Rebus can store subscriptions in SQL Server, and in an XML file (which is not recommended for most scenarios). And then there's packages that allow you to store subscriptions in RavenDB, MongoDB, and Postgres.

## A note on RabbitMQ and routing

Since Rebus' RabbitMQ transport implementation implements `IMulticastTransport`, and it can be configured to take responsibility of routing published messages to subscribers, it's not necessary to configure a subscriptions storage if you choose to do so.