The `IReceiveMessages` interface should be implemented to allow Rebus to receive messages.

## Responsibility

The implementor should be able to return a `ReceivedTransportMessage` if one such can be dequeued from the queue underneath, returning `null` if that is not the case. The implementor is free to block while waiting for a message to become available, but it shouldn't do so for longer than a few seconds, because otherwise it would take a long time for Rebus to shut down.

## A little note on separate send and receive transports

Please note that even though message transportation is divided into separate `[[ISendMessages]]` and `IReceiveMessages` interfaces, some functionality requires that they both refer to the same transport - e.g. the `ISendMessages` implementation will be used to moved a failing message to the error queue, but that message was received via `IReceiveMessages`.

Generally speaking, you have to be really aware of what you're doing if you configure the bus to use different transport mechanisms for sending and receiving messages.