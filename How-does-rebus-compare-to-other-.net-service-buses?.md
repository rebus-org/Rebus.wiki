### NServiceBus

The most prominent .NET service bus implementation out there, and the one that inspired me to create Rebus. I like almost everything about _the messaging parts_ of NServiceBus, but I'd say that NServiceBus is _very much a framework_, whereas the Rebus philosophy is to stay small and _library-like_.

This means that NServiceBus can probably do everything that Rebus can do, and in addition to that it can install MSMQ for you, manage environment configurations, install performance counters, host your bus, and probably one million other things.

One core difference between Rebus and NServiceBus, is that Rebus _does not default to using DTC and distributed transactions_. If you're curious, you can read more about Rebus' [[transactions]].

### MassTransit

The most prominent _free_ .NET service bus implementation out there. I don't know that