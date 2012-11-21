Several Rebus options can be configured in XML, which can make your application much more flexible with regards to allowing build scripts and whatnot to transform and adapt configurations to multiple environments. Here is an example app.config/web.config - first the configuration section declaration at the top:

    <configSections>
        <section name="rebus" type="Rebus.Configuration.RebusConfigurationSection, Rebus" />
    </configSections>

and then, some place further down in the file:

    <rebus inputQueue="tradinghub.input" errorQueue="tradinghub.error" workers="1" maxRetries="20">
        <endpoints>
            <add messages="NotificationCenter.Messages" endpoint="notificationcenter.input" />
        </endpoints>
    </rebus>
