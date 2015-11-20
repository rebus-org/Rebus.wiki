When Rebus receives a message, it keeps the message's ID in an in-memory dictionary along with a few pieces of information on when the message was received, etc.

_It also keeps track of how many times it has seen the message before!_

This way, Rebus can see if message delivery has failed a certain number of times (default: 5), and if the same message is received one more time, it will be considered "poisonous", and it will be forwarded to Rebus' error queue.

This way, the message is persisted to be retried at a later time.

Also, Rebus _can_ receive the message and handle it inside of a `TransactionScope` (an "ambient transaction"), provided that you

    Configure.With(...)
        .Options(b => b.HandleMessagesInsideTransactionScope())
        .(...)

some time during the configuration spell. This requires the [Rebus TransactionScope](https://www.nuget.org/packages/Rebus.TransactionScope/) package (and at least .NET 4.5.1, because that's required in order for the ambient transaction to flow properly to continuations when you `await` something.

## How to diagnose what went wrong?

Either you turn to Rebus' log - a full exception will be logged at the WARN level for each delivery attempt, except the last which will be logged as an ERROR.

Moreover, to make it even easier, the full exceptions will also be included in a header inside the message, allowing Rebus Snoop to show you what went wrong.

## Customizing retries

With Rebus, it is assumed that you want to retry delivery when it fails - and by default, it will be delivered 5 times before the message is moved to the error queue.

You can configure the number of retries though - just do something like this:

    Configure.With(...)
        .Options(b => b.SetMaxRetriesFor<Exception>(10))
        .(...)

to increase retries to 10. As you can probably guess, you can customize the number of retries for specific exception types - e.g. like so:

    Configure.With(...)
        .(...)
        .Options(b => 
        {
            b.SetMaxRetriesFor<Raven.Abstractions.Exceptions.ConcurrencyException>(10);
            b.SetMaxRetriesFor<System.ApplicationException>(0);
        })
        .(...)

to increase the chance of overcoming transient exceptions that are prone to happen often and decrease the chance of clogging the input queue with a message that leads to something that can most likely not be overcome.

## A word of warning

If you configure Rebus to retry messages many times, the in-memory list of exception details could grow quite large, effectively generating the symptoms of a memory leak. Therefore, Rebus will keep at most 10 pieces of full exception details around, trimming the list of the oldest whenever a new one arrives.