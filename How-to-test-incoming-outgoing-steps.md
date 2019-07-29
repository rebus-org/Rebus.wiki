If you are extending Rebus by inserting steps into either the incoming or the outgoing pipelines, you might want to test that those steps work too.

An example could be this step that copies the value of the current principal's `http://schemas.xmlsoap.org/ws/2005/05/identity/claims/upn` claim to an outgoing header:

```csharp
[StepDocumentation("Sets the 'x-upn' header on outgoing messages to the current user's UPN")]
class SetUsernameOutgoingStep : IOutgoingStep
{
    public Task Process(OutgoingStepContext context, Func<Task> next)
    {
        var upn = ClaimsPrincipal.Current?.FindFirst(ClaimTypes.Upn)?.Value;

        if (upn != null)
        {
            var message = context.Load<Message>();
            var headers = message.Headers;

            headers["x-upn"] = upn;
        }

        return next();
    }
}
```

While it would certainly be possible to simply `new` up the step and exercise it in isolation in a unit test, it's much more interesting to see if it works in conjunction with all the other steps in the pipeline, so we create an integration test for it instead.

In this case, because we're testing an outgoing step, our test should consist of

* a one-way client configured with our step
* a message sent to a queue
* an in-mem network, so we can inspect the sent message

The test could look like this (assuming we're using NUnit):

```csharp
[Test]
public async Task VerifyUpnHeaderIsSet()
{
    // this is the UPN
    var upn = Guid.NewGuid().ToString();

    // establish identity with UPN claim
    var claimsIdentity = new ClaimsIdentity(new[] { new Claim(ClaimTypes.Upn, upn), });
    ClaimsPrincipal.ClaimsPrincipalSelector = () => new ClaimsPrincipal(claimsIdentity);

    // create one-way client
    using (var activator = new BuiltinHandlerActivator())
    {
        var network = new InMemNetwork();

        var bus = Configure.With(activator)
            .Transport(t => t.UseInMemoryTransportAsOneWayClient(network))
            .Options(o => o.Decorate<IPipeline>(c =>
            {
                var pipeline = c.Get<IPipeline>();
                var step = new SetUsernameOutgoingStep();
                return new PipelineStepInjector(pipeline)
                    .OnSend(step, PipelineRelativePosition.Before, typeof(AssignDefaultHeadersStep));
            }))
            .Start();

        // create destination queue
        network.CreateQueue("dst-queue");

        // send string message to destination queue
        await bus.Advanced.Routing.Send("dst-queue", "hej med dig");

        // retrieve message that was sent
        var message = network.GetNextOrNull("dst-queue");

        Assert.That(message, Is.Not.Null, "Expected to receive a message");
        Assert.That(message.Headers, Contains.Key("x-upn").And.ContainValue(upn));
    }
}

```