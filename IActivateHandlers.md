`IActivateHandlers` is the handler activator, and it should be able to instantiate and release handlers.

When a message comes in and needs to be handled, Rebus will call `GetHandlerInstancesFor<TMessage>()` on it, expecting in return a sequence of objects that implements `IHandleMessages<TMessage>`.

After passing the gross sequence of handlers through the available implementation of `IInspectHandlerPipeline`, the resulting pipeline will be invoked for each logical message contained in the received physical transport message.

In the end, the enstire sequence of handler instances will be passed to the `Release` function of the handler activator, allowing it to clean up resources and dispose of stuff that needs to be disposed.