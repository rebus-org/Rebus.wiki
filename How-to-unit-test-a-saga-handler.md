Since sagas are slightly more involved than ordinary messages handlers, Rebus has special support to help you test those. Sagas differ from ordinary message handlers in the sense that 

* correlation of incoming messages, and
* inspection of saga state before/after message handling, and
* various events that pertain to Rebus' management of saga state

become important aspects of the test.

Here's an example:

