Rebus is very extensible. The core of Rebus is pretty small, and most of Rebus' functionality is in fact implemented by plugging in pipeline steps and inserting decorators in various places.

On this page, you can get an overview over the available extensibility points.

# Decorators with Injectionist

Rebus uses [Injectionist](https://github.com/rebus-org/Injectionist) to configure itself when you invoke the configuration API.

Injectionist is a simple, IoC container-like thing, that allows you to register implementations of various interfaces and have them resolved, recursively resolving any necessary dependencies. You can read more about Injectionist in its [README](https://github.com/rebus-org/Injectionist/blob/master/README.md).

Rebus relies heavily on decorators to do its things, and you too can leverate the Injectionist's decoration capabilities. In fact, any of Rebus' abstractions can be decorated if you like - you can even replace any of Rebus' own implementations.

In the [Abstractions](#Abstractions) chapter you can see which abstractions (or "services") Rebus relies on, which you can provide an implementation for or customize by a decorator, and in the [Pipelines](#Pipelines) chapter you can get some more information about the special `IPipeline` service which is probably the one that is decorated the most.

# Abstractions

Rebus (the `RebusBus` class, which is at the center of everything) requires the following dependencies:

* `IWorkerFactory` - responsible for creating `IWorker` instances
* `IRouter` - responsible for looking up message destinations
* `ITransport` - responsible for sending/receiving messages
* `IPipeline` - holds pipeline steps for incoming and outgoing messages
* `IPipelineInvoker` - can be used to invoke a pipeline
* `ISubscriptionStorage` - responsible for persisting subscription information
* `Options` - has a few configuration options
* `IRebusLoggerFactory` - responsible for creating loggers

# Pipelines
