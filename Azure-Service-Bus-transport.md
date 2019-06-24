The Azure Service Bus transport uses Azure Service Bus queues and topics to do its thing(*) It'll do its best to emulate the behavior that you get with the other Rebus transports, but since Azure Service Bus queues do not support real transactions, you might experience a slight change in behavior.

The biggest difference in behavior from the other Rebus transports, is that - if you're in a transaction (i.e. you're in a Rebus message handler, or you've created a `ITransactionContext`) - all outgoing messages are stored in memory and will not actually be sent until the transaction is committed. This is done to avoid having outgoing message "escape" the transaction in the event of a rollback. 

This is probably not a problem for most scenarios, it's just something to keep in mind when you're working with it.

## Long-running message handlers

Since Azure Service Bus' transactional receive works by taking a "peek lock" on the incoming message, it is important that all message handlers are capable of finishing their work well within the peek lock timeout.

Rebus sets the peek lock timeout to 5 minutes, which is currently the maximum supported timeout supported by Azure Service Bus. Rebus is nice enough to correctly abandon failed messages, causing them to be immediately returned to the queue should message handling fail.

If you need longer time to finish your work, you can enable Rebus' automatic peek lock renewal like this:
```csharp
    Configure.With(...)
        .Transport(t => t.UseAzureServiceBus(connectionString, "queue")
                         .AutomaticallyRenewPeekLock())
        .(...)
```
which will cause Rebus to create an async timer along with every received message, allowing the peek lock to be periodically renewed while you work on the message.

**Caution**: Long-running message handlers should generally be avoided because it will be hard to determine from the outside whether something is wrong or if everything is chugging along nicely. Therefore, if you can, prefer to break down your work into several smaller bits which can complete/fail/be retried individually.

----

*: When your Azure Service Bus instance (or "namespace", as they call it) is on the Basic tier, topics are not available. Rebus can work with that too, but it makes pub/sub messaging more cumbersome, because you need to configure some kind of [[subscription storage|ISubscriptionStorage]].

If you create your Azure Service Bus instance on the Standard tier, Rebus will use topics and thus make use of ASB's native pub/sub capabilities, making it unnecessary to supply a way for Rebus to store subscriptions.