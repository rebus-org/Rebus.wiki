When Rebus receives messages, it does this by establishing a transaction context (something that implements `ITransactionContext`), which is then used throughout handling the message to perform actions in the right order.

It can be boiled down to _wanting to support at least once delivery_, which means that _Rebus must never delete a message from a queue before it has been fully handled_.

This can be achieved by always performing tasks in the right order:

1. Receive message
1. Do work(*)
1. Delete message

and then just not perform step 3 if step 2 fails.

if you're in a message handler, you can have an `IMessageContext` injected and use its `TransactionContext` property, if you're in the [incoming messages pipeline|Incoming messages pipeline] you can use the [incoming step context|Incoming step context] to `Load<ITransactionContext>()` - and even if you don't have access to these things, you can always fall back to getting it via `AmbientTransactionContext.Current` which is a logically thread-bound instance (i.e. it "flows" properly across continuations)