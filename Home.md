![Bedford OB](http://mookid.dk/oncode/wp-content/2011/10/logo400x150.png)

# Welcome dear friend!

Welcome to the official Rebus documentation wiki! In here, you will find a few snippets and some words about Rebus. If haven't already done it, you might want to read the [[introduction]].

# Getting started

### Get the library
Rebus depends on .NET 4 and can be found by searching for NuGet packages _including pre-release packages_ with the text "rebus". If you're a PSH kind of guy, you could e.g. `install-package rebus.castle.windsor -pre -project NameOfYourProject`.

### Getting started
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