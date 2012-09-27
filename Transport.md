Choosing a transport, i.e. which mechanism will actually transfer your messages, has a great impact on the characteristics you can expect from your service bus. In Rebus' current state, only the MSMQ transport is close to be considered a little bit mature ;)

## Configuring it

### MSMQ transport

Using the [[Configuration API]], you may configure your Rebus to use MSMQ transport like so:

    Configure.With(...)
        .Transport(t => t.UseMsmqAndGetInputQueueNameFromAppConfig())
        // etc

which will make Rebus send and receive messages using MSMQ, getting the names of the input queue and the error queue from the Rebus configuration section of your app.config/web.config. The Rebus configuration section might look like this - first, the `<configSections>` element:

    <configSections>
        <section name="rebus" type="Rebus.Configuration.RebusConfigurationSection, Rebus" />
    </configSections>

and then the actual `<rebus>` element:

    <rebus inputQueue="my-service.input" errorQueue="my-service.error" />

This is the preferred way of configuring Rebus with MSMQ, because it gives you the most flexible way of specifying these very infrastructurey things. You can, however, if you want, specify the queue names directly in the code like this:

    Configure.With(...)
        .Transport(t => t.UseMsmq("my-service.input", "my-service.error"))
        // etc

which will make Rebus send and receive messages using MSMQ, receiving messages from the `my-service.input` queue, and using `my-service.error` as the error queue.

No matter how you specify the queue names, the queues will automatically be created if they do not already exist. They will automatically be made transactional, and the owner will be the current user, and local administrators will be granted full rights to the queues.

### Encrypted MSMQ transport

If you're worried that someone might eavesdrop and read the messages that your applications are sending and receiving, you can enable the encrypted MSMQ transport. It can be done either the preferred way, i.e. by configuring the names and stuff in XML:

    Configure.With(...)
        .Transport(t => UseEncryptedMsmqAndGetConfigurationFromAppConfig())
        // etc

accompanied by something like this (the key can be generated with the `RijndaelManaged` class, or you can leave the generation to Rebus by trying to start the bus without it):

    <rebus inputQueue="my-service.input" errorQueue="my-service.error">
        <rijndael key="oA/ZUnFsR9w1qEatOByBSXc4woCuTxmR99tAuQ56Qko="/>
    </rebus>

or, if you prefer, you can specify everything in code like this:

    Configure.With(...)
        .Transport(t => UseEncryptedMsmq("my-service.input", "my-service.error", key))
        // etc

The encryption relies on the same key being configured in all Rebus apps that should be able to communicate.

### RabbitMQ transport

A transport implementation for RabbitMQ is being developed and tested at the moment, so if you include the `Rebus.RabbitMQ` package, you can go

    Configure.With(...)
        .Transport(t => t.UseRabbitMqAndGetInputQueueNameFromAppConfig())
        // etc

as well. As RabbitMQ is a totally different beast compared to MSMQ, there's some other really interesting options available for the RabbitMQ transport as well. Please check out the [[RabbitMQ transport]] for more information.

### Other transports

A transports implementation exists for Azure as well, but it's to be considered _very immature_ - even compared to the RabbitMQ transport. If the Azure transport eats your sandwich, steals your wife, and just generally ruins your life, don't come to me, all angry and tearful, blaming me. I warned you.