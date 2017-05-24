As described on [the transactions page](https://github.com/rebus-org/Rebus/wiki/Transactions), Rebus does not use DTC or any other kind of distributed transaction mechanism – instead, it will simply ensure that your handlers are invoked in the right way, thus making it possible to preserve a strict _at least once_-delivery guarantee throughout.

But what does that mean?

## Which delivery guarantees are there?

When talking about which guarantees can be provided by messaging systems, they fall into three categories:

1. _Exactly Once_(*)
1. _At Most Once_
1. _At Least Once_

_Exactly once_ has a (*) next to it, because in the general case, it is simply not possible 😄 

## At Most Once

The _At Most Once_ delivery guarantee covers the case when you are guaranteed to receive all messages either once, or maybe not at all.

This type of delivery guarantee can arise from your messaging system and your code performing its actions in the following order:

    1. Remove message from queue
    2. Start work transaction
    3. Handle message (your code)
    4. Success?
        Yes:
            1. Commit work transaction
        No: 
            1. Roll back work transaction
            2. Put message back into the queue

In the sunshine scenario, this is all well and good – your messages will be received, and work transactions will be committed, and you will be happy.

However, the sun does not always shine, and stuff tends to fail – especially if you do enough stuff. Consider e.g. what would happen if anything fails after having performed step (1), and then – when you try to execute step (4)/(2) (i.e. put the message back into the queue) – the network was temporarily unavailable, or the message broker restarted, or the machine decided to reboot because it had installed an update.

---
(*) Because of [CAP](https://en.wikipedia.org/wiki/CAP_theorem)