If the purpose of your Rebus endpoint is to function as a router, i.e. an endpoint whose only purpose in life is to receive messages to immediately forward them to another queue, then Rebus provides a nice API that enables this.

You configure it by using the `AddTransportMessageForwarder` in the `.Routing(..)` configurer, e.g. going
```csharp
Configure.With(...)
    .(...)
    .Routing(r => r.AddTransportMessageForwarder(async transportMessage => {
        var headers = transportMessage.Headers; //< Dictionary<string, string>
        var body = transportMessage.Body;       //< byte[]

        // return action here:
        return ForwardAction.ForwardTo("another-queue");
    }))
    .Start();
```