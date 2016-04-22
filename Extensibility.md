Rebus is very extensible. The core of Rebus is pretty small, and most of Rebus' functionality is in fact implemented by plugging in pipeline steps and inserting decorators in various places.

On this page, you can get an overview over the available extensibility points.

# Decorators with Injectionist

Rebus uses [Injectionist](https://github.com/rebus-org/Injectionist) to configure itself when you invoke the configuration API.

Injectionist is a simple, IoC container-like thing, that allows you to register implementations of various interfaces and have them resolved, recursively resolving any necessary dependencies. You can read more about Injectionist in its [README](https://github.com/rebus-org/Injectionist/blob/master/README.md).

Rebus relies heavily on decorators to do its things, and you too can leverate the Injectionist's decoration capabilities. In fact, any of Rebus' abstractions can be decorated if you like - you can even replace any of Rebus' own implementations.



# Abstractions

# Pipelines
