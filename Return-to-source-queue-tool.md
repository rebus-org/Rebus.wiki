In order to make it easy (and scriptable) to move messages back into their source queues, a simple tool has been made (currently in MSMQ flavor only) that can do just that.

You can download it here (MSMQ): http://mookid.dk/oncode/wp-content/2013/06/returnToSourceQueue.msmq_.zip

## What was that?

When the handling of a message fails too many time, the message is moved into an error queue. This ensures that a failing message does not prevent the service from handling messages.

When it is moved to the error queue, Rebus will add _the original input queue_, a.k.a. _the source queue_ in a header on the message - this way, we can see which queue the message was originally delivered to, and we can retry the message some time in the future when we have fixed whatever it was that made the message undeliverable.

## How to use the tool

Unzip the ZIP file from above and run the script - then it will ask for all the necessary information. You may also run the script with `?` as the argument, and then you'll get a help page that explains the different command line parameters.

## Options

The script needs the name of an error queue to run.

Then it has two modes of operation:

* auto: it will quickly run through all the messages and move them back
* prompt: for each message, you will be prompted whether that message should be moved back

Moreover, it can perform a _dry run_, i.e. it can simulate a run.

## ReturnToSourceQueue.RabbitMq

Sorry, but the tool has not yet been made in a Rabbit flavor.