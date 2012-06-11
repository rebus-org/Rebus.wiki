The `IReceiveMessages` interface should be implemented to allow Rebus to receive messages.

## Responsibility

The implementor should be able to return a `ReceivedTransportMessage` if one such can be dequeued from the conceptual queue underneath, returning `null` if that is not the case.

## A little note on separate send and receive transports

Please note that even though message transportation is divided into separate `[[ISendMessages]]` and `IReceiveMessages` interfaces, some functionality requires that they both refer to the same transport - e.g. the `ISendMessages` implementation will be used to moved messages to the error queue, but those messages will be received via `IReceiveMessages`.