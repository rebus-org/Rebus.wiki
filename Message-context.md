Rebus' message context is available when you're inside a message handler. It's accessed via the `MessageContext` class, e.g. like so

    var currentContext = MessageContext.GetCurrent();

or possibly by checking `MessageContext.HasCurrent` if you're unsure whether your code will be running within a message handler.

The message context is thread-bound, which means that it can be accessed from anywhere inside the call stack inside a message handler, as long as you're on the original worker thread.

Rebus relies on the message context to do some of its things, e.g. it needs the message context to be able to reply to a message that is currently being handled.

You may also access the message context which in turn gives you access to

* the ID of the incoming transport message
* the return address (if any) of the message
* the headers of the incoming transport message
* an items collection that you may use to store things for the duration of the message context
* the logical message that's currently being handled
* a method: `Abort()` - that allows you to signal to Rebus that it should stop dispatching the message to any more handlers

### Just a note on Abort

The `Abort()` method is useful when you have some kind of message handler, e.g. like so:

    public class AuthenticationThingie : IHandleMessages<object> { ... }

that you've configured to always be first in the [[message handler pipeline]] by going

    Configure.With(...)
        .SpecifyOrderOfHandlers(s => s.First<AuthenticationThingie>())
        .(...)

which will then allow you to e.g. look for the presence of, say, a `username` header and do a look-up in the database for a user account with that name, and - in the event that an account could not be found - abort the message handling after the `AuthenicationThingie` exits by calling `MessageContext.GetCurrent().Abort()`.