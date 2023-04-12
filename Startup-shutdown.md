# Startup

When Rebus is started (and it is a normal instance, i.e. one capable of receiving messages too) it'll start receiving messages right away.

If you want to do something with the bus (e.g. subscribe to something) before that, you have a couple of options for doing so. Your preferred way depends on how you have chosen to integrate with an IoC container.

## Using the `Configure.With(...)` type of configuration

When working with some IoC containers, you'll configure Rebus by going

```csharp
Configure.With(new SomeKindOfContainerAdapter(container))
	.(...)
	.Start();
```

some place in your application during startup. Instead of calling `Start()` at the end, you can call `Create()` instead, which will return an `IBusStarter`:

```csharp
var starter = Configure.With(new SomeKindOfContainerAdapter(container))
	.(...)
	.Create();
```

which you may then use to do stuff before actually starting the bus. For example, you could do this:

```csharp
var bus = starter.Bus; //< this is a fully functional bus that has not yet been started

Task.WaitAll(
	bus.Subscribe<SomeEvent>(),
	bus.Subscribe<AnotherEvent>(),
	bus.Subscribe<LastEvent>()
);

// now start the bus
starter.Start();
```

Another situation where you might want to delay starting the bus, is when you're using an IoC container that does not have a clear separation between the REGISTER phase and the RESOLVE/RELEASE phase. So, to avoid receiving messages before having made all of your container registrations, you can do something like this during startup:

```csharp
var starter = Configure.With(new SomeKindOfContainerAdapter(container))
	.(...)
	.Create();

// fictional registration extensions
container.RegisterRebusHandler<SomeHandler>();
container.RegisterRebusHandler<AnotherHandler>();
container.RegisterRebusHandler<LastHandler>();

// now start the bus
starter.Start();
```


# Shutdown