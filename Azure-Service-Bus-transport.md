The Azure Service Bus transport uses [Azure Service Bus queues]() to do its thing. It'll do its best to emulate the behavior that you get with the other Rebus transports, but since Azure Service Bus queues do not support real transactions, you might experience a slight change in behavior.

The biggest difference in behavior from the other Rebus transports, is that - if you're in a transaction (i.e. you're in a Rebus message handler, or you've created a `TransactionScope`) - all outgoing messages are stored in memory and will not actually be sent until the transaction is committed. This is done to avoid having outgoing message "escape" the transaction in the event of a rollback. 

This is probably not a problem for most scenarios, it's just something to keep in mind when you're working with it.

## Long-running message handlers

Since Azure Service Bus' transactional receive works by taking a "peek lock" on the incoming message, it is important that all message handlers are capable of finishing their work well within the peek lock timeout.

Rebus sets the peek lock timeout to 5 minutes, which is currently the maximum supported timeout supported by Azure Service Bus.

If you need longer time to finish your work, you can either a) renew the peek lock manually by invoking a special renewal method (an `Action`) that is passed into the `Items` collection on the message context, or b) have Rebus automatically renew the peek lock for as long as the message processing takes.

### Manually renewing the peek lock

The method can be found under the key specified by the const string `AzureServiceBusMessageQueue.AzureServiceBusRenewLeaseAction`, so a typical long-running handler whose definition looks like this:

    public class GoSlowHandler : IHandleMessages<GoSlow>
    {
        readonly IMessageContext _messageContext;

        public GoSlowHandler(IMessageContext messageContext)
        {
            _messageContext = messageContext;
        }

        // ...
    }

can implement its `Handle` method by periodically scheduling a peek lock renewal like this:

    public void Handler(GoSlow message)
    {
        using(var peekLockRenewalTimer = new System.Timers.Timer(60 * 1000))
        {
            peekLockRenewalTimer.Elapsed += delegate
            {
                var items = _messageContext.Items;
                var key = AzureServiceBusMessageQueue.AzureServiceBusRenewLeaseAction;
                var renewPeekLock = (Action)items[key];

                renewPeekLock();
            };
            peekLockRenewalTimer.Start();

            HandleMessageForAsLongAsItTakes(message);
        }
    }

allowing it to handle the message forever, if that is what it takes.

Of course, care should be taken to avoid clogging your handlers with long-running operations - and you might also want to isolate the renewal action invocation in some kind of wrapper that allows your handler code to stay clean - e.g. something like this:

    public void Handler(GoSlow message)
    {
        using(_longRunningOperation.Begin())
        {
            HandleMessageForAsLongAsItTakes(message);
        }
    }

where the `System.Timers.Timer` and `IMessageContext` action is hidden behind an interface that looks like this:

    public interface ILongRunningOperation
    {
        IDisposable Begin();
    }

### Have Rebus automatically renew the peek lock

When you configure the Azure Service Bus transport, just call the `AutomaticallyRenewPeekLockEvery` method with a `TimeSpan` as its argument, e.g. like this:

    Configure.With(...)
        .Transport(t => t.UseAzureServiceBus(connectionString, "input", "error")
                         .AutomaticallyRenewPeekLockEvery(TimeSpan.FromMinutes(4.5))
        .(...)

in order to have the peek lock renewed at 4.5 minute intervals.