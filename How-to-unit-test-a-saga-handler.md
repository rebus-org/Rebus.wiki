Since sagas are slightly more involved than ordinary messages handlers, Rebus has special support to help you test them: A little helper thing called `SagaFixture`.

Sagas differ from ordinary message handlers in the sense that 

* correlation of incoming messages, and
* inspection of saga state before/after message handling, and
* various events that pertain to Rebus' management of saga state

become important aspects of the test.

## Overview

You need to install the [`Rebus.TestHelpers`](https://www.nuget.org/packages/Rebus.TestHelpers/) NuGet package, and then you'll get access to `SagaFixture`. It can be used like this:
```csharp
[Test]
public void CanDoStuff()
{
    // you create a fixture for your saga
    using (var fixture = SagaFixture.For(() => new YourSaga()))
    {
        // and then you do stuff in here - e.g. deliver a message:
        fixture.Deliver(new SomeMessage());

        // or inspect the saga data
        var data = fixture.Data
            .OfType<YourSagaData>()
            .Single(d => d.SomeField == "whatever");
        
        Assert.That(data.SomeOtherField, Is.EqualTo("cool"));

        // and more :)
    }
}
```

Read on for a fuller example. 😊

## Example

Here's an example: In the "[[How to unit test a message handler]]" example, you can see how a simple message handler can be tested. Let's extend the example by turning it into a saga, so we can

* make it idempotent towards email addresses (it doesn't make sense to run two concurrent invitation flows for the same email address), and
* make it consist of multiple steps: Send an invitation email, and then after a week: Re-send the invitation email (in case the first one was missed), and then after yet another week: Abort the invitation process.

thus turning the process of inviting a user into a process governed by a ["process manager"](https://www.enterpriseintegrationpatterns.com/patterns/messaging/ProcessManager.html) (which is what this type of "sagas" are called in the literature).

First, let's turn the code into this – now it's called `InviteNewUserSaga`, because it handles more than one message, and it's slightly longer: 😁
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

### Logic to test

For each message handled, the logic is as follows:

* `InviteNewUserByEmail`: We get the necessary data from the message and its headers, then we store the email address in the saga data, and then we send a `ResendInvitation` to our future selves.
* `UserSuccessfullyRegistered`: We simply mark the saga as completed, which means it'll get deleted.
* `ResendInvitation`: When we receive this, a week has passed by, and the saga is still alive – it means that the user has NOT completed the registration at this point, so we resend the invitation, and then we send an `AbortInvitation` command to our future selves.
* `AbortInvidation`: If the saga is STILL alive at this point, the email recipient has not completed registration within 14 days, so we just stop trying at this point. 

A real user registration flow could probably contain more sophisticated handling of deviations from the sunshine scenario, but this will do for this example. 😃 

If you install the [`Rebus.TestHelpers`](https://www.nuget.org/packages/Rebus.TestHelpers/) NuGet package, you'll get access to a `SagaFixture`, which is a great way to test your sagas.

Check this out! 😉 

### How to use it?

`SagaFixture` actually spins up a full Rebus instance, using in-mem implementations of transport, subscriptions, sagas, timeouts, etc., so it's fully capable and very realistic. This is great, because then there's very little difference between exercising your code with `SagaFixture` and how it's going to run when activated in an actual application.

Let's test that `InviteNewUserByEmail` actually starts a new saga instance:
```csharp
[Test]
public void CanInitiateRegistration()
{
    var bus = new FakeBus();
    var invitationService = A.Fake<IInvitationService>();
    var headers = new Dictionary<string, string> { { Headers.SentTime, DateTimeOffset.Now.ToString("o") } };
    var messageContext = new FakeMessageContext(headers: headers);

    using (var fixture = SagaFixture.For(() => new InviteNewUserSaga(bus, invitationService, messageContext)))
    {
        fixture.Deliver(new InviteNewUserByEmail("hello@rebus.fm"));

        var data = fixture.Data.OfType<InviteNewUserSagaData>()
            .FirstOrDefault(d => d.EmailAddress == "hello@rebus.fm");

        Assert.That(data, Is.Not.Null);
        Assert.That(data.EmailAddress, Is.EqualTo("hello@rebus.fm"));
    }
}

```