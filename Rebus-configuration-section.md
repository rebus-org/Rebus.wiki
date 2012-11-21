Several Rebus options can be configured in XML, which can make your application much more flexible with regards to allowing build scripts and whatnot to transform and adapt configurations to multiple environments. Here is an example app.config/web.config - first the configuration section declaration at the top:

    <configSections>
      <section name="rebus" type="Rebus.Configuration.RebusConfigurationSection, Rebus" />
    </configSections>

and then, some place further down in the file -

### Typical Rebus configuration example

    <rebus inputQueue="myService.input" errorQueue="error@anotherMachine" workers="10" maxRetries="5">
      <endpoints>
        <add messages="AnotherService.Messages" endpoint="anotherService.input@yetAnotherMachine" />
      </endpoints>
    </rebus>

In this example, the endpoint is configured to receive messages from the queue `myService.input`, which will be automatically created when the bus starts up. The endpoint is configured to tolerate `maxRetries="5"` message delivery failures, until the message will be moved to the error queue `error` on the machine with hostname `anotherMachine`.

The endpoint will start 10 workers when it starts up, which means that at most 10 messages can be processed in parallel.

And then, when the bus does a `bus.Send` or a `bus.Subscribe` with a message type from the `AnotherService.Messages` assembly, the message (or, when subscribing: the subscription request) will be routed to `anotherService.input` on host `yetAnotherMachine`.