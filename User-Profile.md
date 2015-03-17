Mocking the user profile:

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