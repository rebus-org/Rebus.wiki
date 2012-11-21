Several Rebus options can be configured in XML, which can make your application much more flexible with regards to allowing build scripts and whatnot to transform and adapt configurations to multiple environments. Here is an example app.config/web.config - first the configuration section declaration at the top:

    <configSections>
      <section name="rebus" type="Rebus.Configuration.RebusConfigurationSection, Rebus" />
    </configSections>

and then, some place further down in the file:

    <rebus inputQueue="myService.input" errorQueue="error" workers="10" maxRetries="5">
      <endpoints>
        <add messages="AnotherService.Messages" endpoint="anotherService.input" />
      </endpoints>
    </rebus>
