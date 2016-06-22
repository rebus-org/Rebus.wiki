When sending outgoing messages, the message gets passed through the outgoing pipeline - no matter if the message is sent with `Send`, `SendLocal`, `Reply`, etc.

Rebus will add the sent message to a new [[outgoing step context|Outgoing step context]] and then invoke its pipeline of outgoing message steps.

See the [[log message pipelines|Log message pipelines]] page for information on how to get to see what the pipeline contain.