This is easy: Since Rebus handlers are just your own classes that implement `IHandleMessages<TMessage>`, and since your messages are most likely simple DTOs, then testing your handlers is as simple as `new`ing them up, possibly injecting some fake things, and then exercising them like you would any other class.

Consider this example, where my handler for the simple `InviteNewUserByEmail` message looks like this:
```csharp
public class InviteNewUserByEmailHandler : IHandleMessages<InviteNewUserByEmail>
{
    readonly IInvitationService _invitationService;

    public InviteNewUserByEmailHandler(IInvitationService invitationService)
    {
        _invitationService = invitationService;
    }

    public async Task Handle(InviteNewUserByEmail message)
    {
        await _invitationService.Invite(message.EmailAddress);
    }
}
```
If I want to test this and verify, that the `Invite` method of `IInvitationService` is called as expected, I can simply do this (here using [`FakeItEasy`](https://fakeiteasy.github.io/) to create a dynamic mock):
```csharp
[TestFixture]
public class InviteNewUserByEmailHandlerTest
{
    [Test]
    public async Task CanInviteNewUserByEmail()
    {
        // arrange
        var invitationService = A.Fake<IInvitationService>();
        var handler = new InviteNewUserByEmailHandler(invitationService);

        // act
        await handler.Handle(new InviteNewUserByEmail("hello@rebus.fm"));

        // assert
        A.CallTo(() => invitationService.Invite("hello@rebus.fm")).MustHaveHappened();
    }
}
```
and that is basically it! 😄 