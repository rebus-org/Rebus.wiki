In order to provide a mechanism that you can use to track cause and effect in your event-driven systems, Rebus supports automatic flow of correlation IDs.

This means that Rebus will automatically provide a correlation ID on all outgoing messages, based on this logic:

* if the message has a correlation ID already (e.g. provided explicitly when sending the message): leave it alone
* if we're in a message handler: use the correlation ID of the message currently being handled
* else: use the message ID of the message being sent

which will be put in the `rbs2-corr-id` header of the outgoing transport message.


## So how do I put this to use?

One thing that has proven to be useful is to _use the correlation ID of an incoming message as a context variable in your logging framework_ - e.g. with Log4Net, you'd set `ThreadContext.Properties["CorrelationId"] = correlationIdOfMessageBeingHandled` (e.g. by using the `BeforeMessageHandled` event from [`Rebus.Events`](https://github.com/rebus-org/Rebus.Events), or simply by inserting a step into the [incoming messages pipeline](https://github.com/rebus-org/Rebus/wiki/Incoming-messages-pipeline)), allowing the logger to include the ID in each emitted log line by having `%property{CorrelationId}` in its layout.

In fact, this mechanism has proven to be so useful that Rebus' Log4Net, NLog, and Serilog integrations automatically use the appropriate logger context mechanisms to do just that.

This way, when you're querying across all of your log files to track why something happened, you can easily backtrack events and figure out where and why something happened.