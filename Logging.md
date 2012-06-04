##Configuring it

As mentioned in the description of the [[Configuration API]], logging must be configured as the first thing. This is to ensure that logging is properly set up for the other configurers in case they feel like logging.

A couple of logging options are included in the box, including logging to the console and via `System.Diagnostics.Trace`. They can be configured like so:

    Configure.With(...)
        .Logging(l => l.Console())
        // etc

in order to set up plain and unsexy console output logging, or 

    Configure.With(...)
        .Logging(l => l.ColoredConsole())
        // etc

to add some colors to the console logging. `System.Diagnostics.Trace` logging can be set up with

    Configure.With(...)
        .Logging(l => l.Trace())
        // etc

whereas logging can be disabled alltogether with

    Configure.With(...)
        .Logging(l => l.None())
        // etc

As default, logging will be colored console logging.

Rebus can use [Log4net](http://logging.apache.org/log4net/) as well if you include the `Rebus.Log4Net` package. Then, you can go ahead and do your usual Log4Net configuration, and then you can Rebus-enable it by doing it like this:


    Configure.With(...)
        .Logging(l => l.Log4Net())
        // etc

## How does it work?

Because logging is such a vital part of most applications, and logging should be available to all classes if they want it, it's implemented in a special way with Rebus. The way it's implemented allows for all classes, no matter how deep they're located architecturally, to get a hold of a `Rebus.Logging.ILog` instance by doing this funny thing:

    using Rebus.Logging;

    class MyClass
    {
        static ILog log;

        static MyClass()
        {
            RebusLoggerFactory.Changed += f => log = f.GetCurrentClassLogger();
        }
    }

This thing may look pretty weird at first, but it has several nice properties:
* Allows for logger instances to be specific for each class - the `GetCurrentClassLogger()` method may inspect the stack frame and create a logger instance that contains the name of the class.
* Allows for the logger instance to be static and shared among class instances, allow for the expensive stack frame inspection to happen only once.
* Allows for all classes to easily log stuff the right way.

This is also how all of Rebus' classes do their logging.