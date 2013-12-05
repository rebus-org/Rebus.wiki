The Azure Service Bus transport will automatically ensure that a topic exists called `Rebus`. All Rebus activity will happen inside this single topic, so you're free to use the same Azure Service Bus namespace for other, non-Rebus related things.

The transport will create a subscription for each "input queue", which will function as a logical queue.

Each subscription will filter messages by the logical input queue name (which is the same as the name of the subscription, and which is passed as a custom property on the `BrokeredMessage`), allowing it to receive only messages meant for that particular client.

The reason only one single topic is used, is because Azure Service Bus only supports transactional bus operations that span one single topic - and by restricting all action to the `Rebus` topic, Rebus can guarantee that messages are received and sent atomically, satisfying the same transactional guarantees as the MSMQ and RabbitMQ transports.
