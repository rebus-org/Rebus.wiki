If you intend to do something with a database in a message handler, and you want the handling of the incoming message to function as a "unit of work", then you might want to check out this page :)

## What is a unit of work?

You can read [Fowler's ubiquitous description](http://martinfowler.com/eaaCatalog/unitOfWork.html) if you're interested in the details, but it basically boils down to this: _You want to do stuff - either fully, or not at all_.

Usually, when your "stuff" is "doing work in a database", you will use that database and its ability to 

* start a transaction before you start doing stuff
* do stuff as part of the transaction
* commit the transaction if all goes well
* roll back the transaction if something fails

These things can of course be implemented in an ad-hoc fashion whenever you need it, but it's usually better implemented by hooking into Rebus in the right places - this is what we'll talk about here.

## Hooking into Rebus in the right places

Rebus receives each message inside an `ITransactionContext` which [[can always be accessed somehow|Transaction context#accessing-the-transaction-context]]. The transaction context has an `Items` dictionary that we can use to stash things for the duration of handling a message, and it has a way of enlisting actions to be executed at the right time.

## An example

In this example, we're using Castle Windsor as the IoC container, and we want to make an Entity Framework database context called `MyDatabaseContext`.

All serious IoC containers can resolve instances by using some kind of factory method, and we'll use that mechanism to set up injection of `MyDatabaseContext` by having the `GetDatabaseContext` method called like this:

```
container.Register(
    Component.For<MyDatabaseContext>()
        .UsingFactoryMethod(k => GetDatabaseContext(), managedExternally: true)
        .LifestyleTransient()
);
```

Note that since Windsor has a default lifestyle of SINGLETON, we need to specify `LifestyleTransient` in order to have the method called each time it needs to be resolved. Moreover, since Windsor [is so helpful](http://kozmic.net/2010/08/19/must-windsor-track-my-components/), we take over tracking by setting `managedExternally: true`.

And then, the actual logic to get the database context and hook it up with Rebus' transaction context goes like this:
```
MyDatabaseContext GetDatabaseContext()
{
    // this method must never be called outside of a Rebus message handler
    var transactionContext = AmbientTransactionContext.Current;
    if (transactionContext == null) {
        throw new InvalidOperationException("Tried to get tx context outside of msg handler!");
    }

    return transactionContext
        .GetOrAdd("current-my-database-context", () => {
            var database = new MyDatabaseContext();

            // when the context is first created, it must be enlisted in the commit..
            transactionContext.OnCommitted(async () => {
                await database.SaveChangesAsync();
            });

            // ...and dispose callbacks on the tx context
            transactionContext.OnDisposed(() => {
                database.Dispose();
            });
        });
}
```

## A more detailed example

A more detailed example showing off Rebus with Castle Windsor and some raw ADO.NET can be found in [the Unit of work sample](https://github.com/rebus-org/RebusSamples/tree/master/UnitOfWork) from the [Rebus samples repository](https://github.com/rebus-org/RebusSamples).