This one is responsible for serializing and deserializing messages. 

It should be capable of transforming a `Message` instance, containing a headers dictionary and possibly multiple logical messages, into a `TransportMessageToSend`, which is basically a headers dictionary and a `byte[]`.

The reverse process consists of transforming a `ReceivedTransportMessage` into the same `Message` instance as before.