Rebus needs to be able to determine who owns a particular message type - this is where `IDetermineDestination` comes in. 

Beware though, that the name is kind of misleading - it doesn't actually determine a destination, it _determines who owns a particular message type_.

Why is this relevant? It's relevant in two scenarios: Whenever you want to _send a message_ and whenever you want to _subscribe to messages_, and in both cases you have decided that you want to rely on the bus routing your messages.

## Sending messages

When you send a message with `bus.Send(message)`, it is assumed that the message is some kind of command or request, and that the bus should figure out who the proper recipient is.

In this case, `IDetermineDestination` will be called with the message type, asking it where to send messages of the specified type.

## Subscribing to messages

When you subscribe to messages of a given type with `bus.Subscribe<TEvent>()`, it is assumed that `TEvent` is the type of some kind of event message, and that the bus should figure out who the publisher of those types of events is.

In this case, `IDetermineDestination` will be called with the `TEvent`type, asking it where to send messages of the specified type.

## What's this thing about _owning a message_?

It's just a way of putting it that will be true in most scenarios: If you structure your projects like this:

* SomeService
* SomeService.Messages

i.e. for each logical service in your application you have a correponding assembly of commands, requests/replies, and events, then you could say that the service _owns those messages_, and the following endpoint mapping would be sufficient for 99% of the cases in all the dependent services:

    <add messages="SomeService.Messages" endpoint="some-service.input" />

## Manual routing

`IDetermineDestination` is only relevant when you want the bus to route your messages (which you should most of the time). You _can_, however, do a `bus.Send(destination, msg)` / `bus.Subscribe<TEvent>(destination)` in order to bypass the destination lookup, and have your messages sent explicitly to the specified endpoint.


