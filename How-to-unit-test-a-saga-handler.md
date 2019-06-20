Since sagas are slightly more involved than ordinary messages handlers, Rebus has special support to help you test them. Sagas differ from ordinary message handlers in the sense that 

* correlation of incoming messages, and
* inspection of saga state before/after message handling, and
* various events that pertain to Rebus' management of saga state

become important aspects of the test.

Here's an example: In the "[[How to unit test a message handler]]" example, you can see how a simple message handler can be tested. Let's extend the example by turning it into a saga, so we can

* make it idempotent towards email addresses (it doesn't make sense to run two concurrent invitation flows for the same email address), and
* make it consist of multiple steps: Send an invitation email, and then after a week: Re-send the invitation email (in case the first one was missed)

thus turning the process of inviting a user into a process, governed by a ["process manager"](https://www.enterpriseintegrationpatterns.com/patterns/messaging/ProcessManager.html) (which is what "sagas" are called in the literature).

First, let's turn the code into this – now it's called `InviteNewUserSaga`, because it handles more than one message, and it's slightly longer 😁:
```csharp
public class InviteNewUserSaga : Saga<InviteNewUserSagaData>,
    IAmInitiatedBy<InviteNewUserByEmail>,
    IHandleMessages<ResendInvitation>,
    IHandleMessages<UserSuccessfullyRegistered>,
    IHandleMessages<AbortInvitation>
{
    readonly IInvitationService _invitationService;
    readonly IMessageContext _messageContext;
    readonly IBus _bus;

    public InviteNewUserSaga(IBus bus, IInvitationService invitationService, IMessageContext messageContext)
    {
        _bus = bus;
        _invitationService = invitationService;
        _messageContext = messageContext;
    }

    protected override void CorrelateMessages(ICorrelationConfig<InviteNewUserSagaData> config)
    {
        config.Correlate<InviteNewUserByEmail>(m => m.EmailAddress, d => d.EmailAddress);
        config.Correlate<UserSuccessfullyRegistered>(m => m.EmailAddress, d => d.EmailAddress);
        config.Correlate<ResendInvitation>(m => m.EmailAddress, d => d.EmailAddress);
        config.Correlate<AbortInvitation>(m => m.EmailAddress, d => d.EmailAddress);
    }

    public async Task Handle(InviteNewUserByEmail message)
    {
        var headerValue = _messageContext.Headers.GetValue(Headers.SentTime);
        var sentTime = DateTimeOffset.ParseExact(headerValue, "o", null, DateTimeStyles.RoundtripKind);
        var emailAddress = message.EmailAddress;

        // store email address in saga data
        Data.EmailAddress = emailAddress;

        // send invitation
        await _invitationService.Invite(emailAddress, sentTime);

        // ensure we resend in one week
        await _bus.DeferLocal(TimeSpan.FromDays(7), new ResendInvitation(emailAddress));
    }

    public async Task Handle(UserSuccessfullyRegistered message)
    {
        MarkAsComplete();
    }

    public async Task Handle(ResendInvitation message)
    {
        var emailAddress = Data.EmailAddress;

        // re-send invitation
        await _invitationService.ResendInvite(emailAddress);

        // ensure we learn that the user never registered
        await _bus.DeferLocal(TimeSpan.FromDays(7), new AbortInvitation(emailAddress));
    }

    public async Task Handle(AbortInvitation message)
    {
        MarkAsComplete();
    }
}
```
The saga data is simple – it looks like this:
```csharp
public class InviteNewUserSagaData : SagaData
{
    public string EmailAddress { get; set; }
}
```
The saga is initiated by the `InviteNewUserByEmail`, as indicated by `IAmInitiatedBy<InviteNewUserByEmail>` – the other message types, `ResendInvitation`, `UserSuccessfullyRegistered`, and `AbortInvitation` are simply handled.

They're all correlated by the value of the `EmailAddress` field contained in the message, which gets correlated with the `EmailAddress` field of the saga data, as indicated by this portion of the code:
```csharp
protected override void CorrelateMessages(ICorrelationConfig<InviteNewUserSagaData> config)
{
    config.Correlate<InviteNewUserByEmail>(m => m.EmailAddress, d => d.EmailAddress);
    config.Correlate<UserSuccessfullyRegistered>(m => m.EmailAddress, d => d.EmailAddress);
    config.Correlate<ResendInvitation>(m => m.EmailAddress, d => d.EmailAddress);
    config.Correlate<AbortInvitation>(m => m.EmailAddress, d => d.EmailAddress);
}
```
For each message handled, the logic is as follows:

* `InviteNewUserByEmail`: We get the necessary data from the message and its headers, then we store the email address in the saga data, and then we send a `ResendInvitation` to our future selves.
* `UserSuccessfullyRegistered`: We simply mark the saga as completed, which means it'll get deleted.
* `ResendInvitation`: When we receive this, a week has passed by, and the saga is still alive – it means that the user has NOT completed the registration at this point, so we resend the invitation, and then we send an `AbortInvitation` command to our future selves.
* `AbortInvidation`: If the saga is STILL alive at this point, the email recipient has not completed registration within 14 days, so we just stop trying at this point. 

A real user registration flow could probably contain more sophisticated handling of deviations from the sunshine scenario, but this will do for this example. 😃 
