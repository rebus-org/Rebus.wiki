## Distributed transactions?

Out of the box, Rebus will NOT use DTC. This is a deliberate design choice, because my opinion is that data consistency and resilience against failures are are much better handled by being conscious about how those things work and what the consequences are.

## So, how does it work then?

