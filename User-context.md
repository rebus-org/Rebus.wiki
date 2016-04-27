In a similar way to how [[Correlation IDs]] work, it can be useful to configure a user context to also flow through message handlers - i.e. _if_ the special header `username` has been added to a handled message, the header should automatically be transferred to all outgoing messages when they're sent.

This page describes how that can be achieved, at the same time serving as an example on how Rebus can be extended.

# Create a configuration extension method

Extend `OptionsConfigurer` by attaching a configuration extension method to the `o` in `.Options(o => ...)` like this:

    public static class UsernameFlowConfigurationExtensions
    {
        public static void EnableUsernameFlow(this OptionsConfigurer configurer)
        {
            // we'll put some code in here in a second
        }
    }

which in the end will provide you with a nice, fluent configuration experience like this:

    Configure.With(activator)
        .Transport(t => t.UseMsmq("username-flow-test"))
        .Options(o => o.EnableUsernameFlow())
        .Start();

# Create an outgoing pipeline step that sets the header

All outgoing messages must be provided with a username _if `Thread.CurrentPrincipal` is set_.

# Create an incoming pipeline step that sets current principal