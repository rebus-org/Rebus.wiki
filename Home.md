![Bedford OB](http://mookid.dk/oncode/wp-content/2011/10/logo400x150.png)

# Introduction

Welcome to the official Rebus documentation wiki! In here, you will find a few snippets and some words about Rebus. 

### What is Rebus?

Rebus is a service bus implementation, similar in nature to NServiceBus, MassTransit, and Rhino ESB. In fact, it was built from the outset to align with NServiceBus in almost every aspect, in order to allow you (and me) to start out with Rebus and feel safe, because it would always be possible to migrate to NServiceBus if Rebus for some reason fell short (which I don't think it will).

### Service bus? Really?

Yes, but it may or may not adhere to your definition of a service bus. You see, the "enterprise service bus" term is severely overloaded, so people mean many different things when they say it. 

When I say "enterprise service bus", I'm talking about a _thing that in a transparent and distributed way enables communication between bounded contexts_. That is, Rebus is present in your bounded contexts, but your code doesn't need to know of the bus or care whether any other bounded contexts are interacting.

Rebus will do this in .NET, and primarily by using MSMQ as a platform to transport messages. Work is ongoing however, to get Rebus working in the same reliable manner with additional transport implementations.

### Technically, what is it?

Rebus is a library that has the `RebusBus` class as its main component. You create an instance of it, and then you start it. When your application shuts down, you remember to dispose it. Therefore, you must take care of hosting the bus yourself, e.g. in your web application process, in your Windows service process, in your console application, etc.

### Feature list

Just bragging. Check out the "Scenarios" section for some words on how real world problems can be solved with some of these building blocks.

* common message exchange patterns like point to point, request/reply, publish/subscribe made easy
* advanced coordination of messages, i.e. process managers (or "sagas" in NServiceBus terminology)
* timeout manager that allows message delivery to be deferred to the future
* subscriptions, sagas and timeouts can be stored in either Microsoft SQL Server, MongoDB, or RavenDB
* polymorphic message dispatch that allows for deriving semantics off of existing messages
* handler pipeline re-ordering
* MSMQ queue inspector
* and more

### Preconditions

It is assumed that the reader is fairly well-accustomed to .NET development, and knows how to e.g. pull down NuGet packages, put in appropriate `using` statements, etc.

# General help

Rebus depends on .NET 4 and can be found by searching for NuGet packages _including pre-release packages_ with the text "rebus". If you're a PSH kind of guy, you could e.g. `install-package rebus.castle.windsor -pre -project NameOfYourProject`.

You might want to take a look at this very simple sample:
* [[Getting started]]

# Configuration
There's basically two ways of configuring Rebus: The [[Configuration API]] and [[Manual configuration]]. The configuration API is the preferred way of configuring stuff when you're well accustomed with what Rebus can do, and you know fairly well how Rebus achieves it, but I strongly encourage you to try configuring Rebus manually as well - just to get a chance to ponder a bit over each of Rebus' dependencies.

The following aspects can be (and some of them must be) configured:
* [[Logging]]
* [[Transport]]
* [[Serialization]]
* [[Routing]]
* [[Handler pipeline]]
* and more

# Scenarios

Here, I will briefly cover different scenarios where Rebus can really help.

* [[Web service integration]]
* [[Handing off work]]
* [[Coordinating stuff that happens over time]]
* and more

and then, a special message if you're [[implementing CQRS]]...