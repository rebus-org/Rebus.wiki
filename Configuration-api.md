The configuration API is a fluent configurer, that revolves around a bunch of configurers and the assumption that you're backing your application with an IoC container. It basically goes like this:

    Configure.With(myContainerAdapter)
        .SomeAspect(s => s.ChooseSomeSetting())
        .CreateBus().Start();

where `myContainerAdapter` is an instance of something that implements `IContainerAdapter`, the purpose of which is to adapt the registration API and a few behavioural aspects of IoC containers to match those required by Rebus. Adapters for Castle Windsor, StructureMap, and Autofac are available in the `Rebus.Castle.Windsor`, `Rebus.StructureMap`, and `Rebus.Autofac` packages.

In the example above, `SomeAspect` and `ChooseSomeSetting()` are just shown in order to exemplify the general pattern where a method is called to choose which aspected should be configured, and in the `Action<TConfigurer>` you can then call stuff in order to have the container adapter register things in the underlying IoC container.

There's one special case to this: The first call to `Configure.With(...)` will return a special configurer, that allows for logging to be configured. This is only possible on the first call, because logging should be properly set up before all the other configurers are run, thus allowing configurers to log things properly.

## What's the minimum needed configuration?

This question can't be answered in one single sentence, because it depends on what you're planning on using Rebus for. Often, when dealing with libraries and frameworks that can be configured, you're better off staying away from configuring stuff explicitly if it is the default anyway, so here's the minimum configuration needed to get up and running with the bus in different modes...

### One-way client mode

This mode isn't completely implemented yet - await issue [#102](https://github.com/mookid8000/Rebus/issues/102). In this mode, the bus doesn't have its own input queue - therefore, it is capable only of sending messages. 

This mode can be useful e.g. in systems where the web tier needs to send commands to application servers, but there's no need for the web tier to receive replies of any kind.

It follows from this that the bus cannot subscribe to anything either.

TODO: configuration sample

### Server

This is the simplest full-duplex mode of the bus. In this mode, the bus needs an input queue and therefore also an error queue. 

The input queue address will be supplied as the `rebus-return-address` header in all sent messages, including the internally used subscription messages (which gets sent when you `bus.Subscribe`).

TODO: configuration sample

### Publisher

The publisher mode covers the fact that the bus can handle the internally used subscription messages, and thus it can `bus.Publish` events as well.

A publisher should have some kind of persistent subscription storage (unless you're really really aware of what you're doing), otherwise subscribers might get dropped in the event of a publisher restart.

TODO: configuration sample

### Orchestrator

The orchestrator is a bus that can contain sagas. Sagas should most likely also be stored somewhere persistent, but it's entirely legal to choose the in-memory saga persister if your sagas are very short-lived and don't need to survive restarts.

TODO: configuration sample

## Implementing your own container adapter

If you're interested in implementing your own adapter, please derive it off of `AbstractContainerAdapter` (which narrows the interface down a bit), and take a look at one of the existing adapter implementations. Your adapter implementation should be able to pass a suite of tests currently residing in the `Contracts` namespace of `Rebus.Tests`.

It should be noted that achieving the right behavior may or may not be trivial, because of subtle differences in how various containers treat e.g. registering the same type as an implementation of multiple services combined with a singleton lifestyle. There's more subleties as well. Please make sure your adapter passes the tests from the test suite...