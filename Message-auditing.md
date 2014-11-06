Rebus can be configured to perform "message auditing", which is the process of _taking a copy of all messages_. This may sound like a daunting task, but it isn't, because messages can only "disappear" in two places:

1. When they have been properly handled
1. When they have been published and there were 0 subscribers

In general, a publisher does not know the number of subscribers (because the transport might implement the multicast), so the safe way of auditing messages is to send a copy of

1. each properly handled transport message with the `rebus-audit-reason` header set to `handled`
1. each published transport message with the `rebus-audit-reason` header set to `published`

to the configured audit queue. Moreover, the audited endpoint's input queue is set in the `rebus-audit-source-queue` header, except for the case that the audited message has been published from a one-way client - in this (uncommon) case, the `rebus-published-by-one-way-client` has been set.

### How to configure it?

You can do it in two ways - either use the code-way and do something like this in the Rebus configuration API:

    Configure.With(adapter)
        .Transport(t => t.UseMsmq("server.input", "error@cpvm010"))
        .(...)
        .Behavior(b => b.EnableMessageAudit("audit@cpvm010"))
        .(...)

in order to send audited messages to the `audit` queue on the machine `cpvm010` (assuming MSMQ here). You may also use the XML-way, which you will probably prefer if your other settings are in XML as well - an typical example can be seen below:

    <?xml version="1.0" encoding="utf-8" ?>
    <configuration>
        <configSections>
            <section name="rebus" type="Rebus.Configuration.RebusConfigurationSection, Rebus" />
        </configSections>

        <rebus inputQueue="server.input"
               errorQueue="error@cpvm010"
               auditQueue="audit@cpvm010"/>
    </configuration>

