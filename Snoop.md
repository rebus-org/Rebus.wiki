![Creepy Eye](http://mookid.dk/oncode/wp-content/2013/01/1358787736_eye.png)
Snoop is a badly named simple MSMQ queue inspector. It's pretty buggy and ugly, and it's very simple... It does however do something that can't easily be done otherwise:

1. provides a way to inspect your MSMQ queues
1. can decode Rebus messages
1. can copy/move/delete messages
1. can show exception details of failed messages
1. can move failed messages back to the source queue (i.e. "retry messages")
1. can purge and delete queues
1. can show the contents of the transactional dead-letter queue

You can download a ZIP file with Snoop here: http://mookid.dk/oncode/wp-content/2013/05/Rebus.Snoop_.zip

![Snoop screenshot](http://mookid.dk/oncode/wp-content/2013/01/snoop-window.png)