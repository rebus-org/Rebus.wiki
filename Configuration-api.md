The configuration API is a fluent configurer, that revolves around a bunch of configurers and the assumption that you're backing your application with an IoC container. It basically goes like this:

    Configure.With(myContainerAdapter)
        .SomeAspect(s => s.ChooseSomeSetting())
        .CreateBus().Start();

where `myContainerAdapter` is an instance of something that implements `IContainerAdapter`, the purpose of which is to adapt the registration API and a few behavioural aspects of IoC containers to match those required by Rebus. Adapters for Castle Windsor, StructureMap, and Autofac are available in the `Rebus.Castle.Windsor`, `Rebus.StructureMap`, and `Rebus.Autofac` packages.

In the example above, `SomeAspect` and `ChooseSomeSetting()` are just shown in order to exemplify the general pattern - a method is called to choose which aspected should be configured, which is passed an `Action<TConfigurer>`, and in the lambda you can call stuff to 