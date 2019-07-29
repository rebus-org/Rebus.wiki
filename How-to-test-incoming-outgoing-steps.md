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