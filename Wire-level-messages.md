## Serialization

By default, Rebus uses the built-in JSON serializer which internally uses the excellent [Newtonsoft JSON.NET](http://json.codeplex.com/). The Newtonsoft DLL is Ilmerged into Rebus, so as to not bother you by that dependency.

## Message encryption

Rebus supports automatic encryption of message bodies, which means that the contents of messages cannot easily be read by eavesdroppers. This can be useful if you're e.g. sending messages containing payroll information, or other kinds of information that should not be readily readable.

You can enable encryption by going:

    Configure.With(...)
        .(...)
        .Decorators(d => d.EncryptMessageBodies("base 64 encoded encryption key"))

or

    Configure.With(...)
        .(...)
        .Decorators(d => d.EncryptMessageBodies())

to pick up the key from the current app.config. In case you forget to provide a valid key, Rebus is nice enough to generate one for you that you may copy into your configuration file and start using :) Rebus will used the built-in functionality in .NET to generate the key.