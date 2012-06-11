The configuration API is a fluent configurer, that revolves around a bunch of configurers and the assumption that you're backing your application with an IoC container. It basically goes like this:

    Configure.With(myContainerAdapter)
        .SomeAspect(s => s.ChooseSomeSetting())
        .CreateBus().Start();

where `myContainerAdapter` is an instance of something that implements `IContainerAdapter`, the purpose of which is to adapt the registration API and a few behavioural aspects of IoC containers to match those required by Rebus. Adapters for Castle Windsor, StructureMap, and Autofac are available in the `Rebus.Castle.Windsor`, `Rebus.StructureMap`, and `Rebus.Autofac` packages.

In the example above, `SomeAspect` and `ChooseSomeSetting()` are just shown in order to exemplify the general pattern where a method is called to choose which aspected should be configured, and in the `Action<TConfigurer>` you can then call stuff in order to have the container adapter register things in the underlying IoC container.

There's one special case to this: The first call to `Configure.With(...)` will return a special configurer, that allows for logging to be configured. This is only possible on the first call, because logging should be properly set up before all the other configurers are run, thus allowing configurers to log things properly.

## Implementing your own container adapter

If you're interested in implementing your own adapter, please derive it off of `AbstractContainerAdapter` (which narrows the interface down a bit), and take a look at one of the existing adapter implementations. Your adapter implementation should be able to pass a suite of tests currently residing in the `Contracts` namespace of `Rebus.Tests`.

It should be noted that achieving the right behavior may or may not be trivial, because of subtle differences in how various containers treat e.g. registering the same type as an implementation of multiple services combined with a singleton lifestyle. There's more subleties as well. Please make sure your adapter passes the tests from the test suite...
