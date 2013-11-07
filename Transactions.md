## Distributed transactions?

Out of the box, Rebus will NOT use DTC. This is a deliberate design choice, because my opinion is that data consistency and resiliency against failures are are much better handled by being conscious about how those things work and what the consequences are.

Another thing is that distributed transactions sacrifice a substantial amount of performance in order to

## So, how does it work then?



## I want to use DTC!

If you want to use DTC, you'll have to do some work yourself. At the moment, no transport implementation exists for Rebus that can enlist in a distributed transaction.

It shouldn't be that hard to create one though, e.g. by grabbing the existing `MsmqMessageQueue`, copy the source code to a new class, e.g. `DtcMsmqMessageQueue`, and then use MSMQ in a way that enlists the queue transaction in a way that allows for DTC escalation.