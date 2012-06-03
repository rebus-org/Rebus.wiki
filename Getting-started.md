This is a very basic example on how to get started.

Create a C# project - any kind of project really, and then find someplace where you can write the following magic spells:

    Configure.With(new WindsorContainerAdapter(new WindsorContainer()))
        .Transport(t => t.UseMsmq("my-service.input", "my-service.error"))
        .DetermineDestination(d => d.Blabla)
        .CreateBus().Start();

