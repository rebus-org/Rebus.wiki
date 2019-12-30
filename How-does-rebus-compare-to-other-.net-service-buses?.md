### NServiceBus

The most prominent .NET service bus implementation out there, and the one that inspired me to create Rebus. I like almost everything about _the messaging parts_ of NServiceBus, but I'd say that NServiceBus is _very much a framework_, whereas the Rebus philosophy is to stay small and _library-like_.

This means that NServiceBus can probably do everything that Rebus can do, and in addition to that it can install MSMQ for you, manage environment configurations, install performance counters, host your bus, and probably one million other things.

One core difference between Rebus and NServiceBus, is that Rebus _does not default to using DTC and distributed transactions_. If you're curious, you can read more about Rebus' [[transactions]].

### MassTransit

The most prominent _free_ .NET service bus implementation out there, and one that I had such a hard time configuring and running in 2010 that I gave up and created Rebus.

I don't know that much about MassTransit, except it seems that RabbitMQ has become the de facto default transport for it. If anyone knows more about this, please enlighten me :)

### ReBus

Many of the features of NServiceBus but free and open source. [https://github.com/rebus-org](https://github.com/rebus-org)

### Rhino Service Bus

### ShuttleESB

### Nimbus

### EasyNetQ

### Other?

Please tell me about them :)