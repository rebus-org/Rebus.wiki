## Routing

RabbitMQ has native support for topic-based messaging, and Rebus will use that capability to implement pub/sub.

Therefore, the following configuration is enough for two Rebus instances to be able to communicate:
```csharp
var subscriber = Configure.With(...)
	.Transport(t = t.UseRabbitMq(connectionString, "my-subscriber"))
	.Start();

var publisher = Configure.With(...)
	.Transport(t = t.UseRabbitMq(connectionString, "my-publisher"))
	.Start();
```
after which you may go
```csharp
await subscriber.Subscribe<MyEvent>();
```
and then the subscriber will be subscribed to everything the publisher publishes like so:
```csharp
await publisher.Publish(new MyEvent(...));
```