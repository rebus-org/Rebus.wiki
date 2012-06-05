This is a very basic example on how to get started.

Create a C# project - any kind of project really - and use NuGet to pull down `Rebus.Castle.Windsor` (and in turn the `Rebus` package), and then find someplace where you can write the following magic spells (in this case, we're pretending to be in a console application):

    // we have the container in a variable, but you would probably stash it in a static field somewhere
    var container = new WindsorContainer();

    Configure.With(new WindsorContainerAdapter(container))
        .Transport(t => t.UseMsmqAndGetInputQueueNameFromAppConfig())
        .DetermineEndpoints(d => d.FromRebusConfigurationSection())
        .CreateBus().Start();

    Console.WriteLine("Press enter to quit");
    Console.ReadLine();

    container.Dispose(); //< always dispose bus when your app quits - here done via the container

and then, before you run it, add the following XML abracadabra to your app.config/web.config:

    <configSections>
        <section name="rebus" type="Rebus.Configuration.RebusConfigurationSection, Rebus" />
    </configSections>

    <rebus inputQueue="my-app.input" errorQueue="my-app.error" workers="1">
        <endpoints>
            <!-- <add messages="SomeAssembly" endpoint="another-app.input"/> -->
        </endpoints>
    </rebus>

Then, see if you can run the program without getting slapped in the face with exceptions and whatnot. If so, try adding a handler to your container:

    container.Register(Component.For<IHandleMessages<DateTime>>().ImplementedBy<PrintDateTime>());

and the handler looks like this:

    public class PrintDateTime : IHandleMessages<DateTime>
    {
        public void Handle(DateTime currentDateTime)
        {
            Console.WriteLine("The time is {0}", currentDateTime);
        }
    }

and then make your app send the current time to itself by doing something like this (before the `Console.ReadLine()`, obviously ;)):

    var timer = new System.Timers.Timer();
    timer.Elapsed += delegate { container.Resolve<IBus>().SendLocal(DateTime.Now); };
    timer.Interval = 1000;
    timer.Start();

which will make the app send the current time to itself every second.

The code shown here can be found in a fully functional and runnable version here: https://github.com/mookid8000/Rebus/tree/master/samples/Rebus.Samples/TimePrinter
    