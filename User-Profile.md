FakeDb substitutes the default `Sitecore.Security.UserProfile` class with the fake implementation (`Sitecore.FakeDb.Profile.FakeUserProfile`) which prevents calls to the database.

The profile can be mocked using the following code:

```csharp
[Fact]
public void HowToMockUserProfile()
{
  var user = 
    Substitute.For<Sitecore.Security.Accounts.User>(@"extranet\John", true);
  user.Profile.Returns(Substitute.For<Sitecore.Security.UserProfile>());

  user.Profile.ClientLanguage.Returns("da");
  user.Profile.Email.Returns("john@mail.com");

  Xunit.Assert.Equal("da", user.Profile.ClientLanguage);
  Xunit.Assert.Equal("john@mail.com", user.Profile.Email);
}
```