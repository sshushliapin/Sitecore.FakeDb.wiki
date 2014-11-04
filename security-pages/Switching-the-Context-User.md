You can switch the context user.

``` csharp
[Fact]
public void HowToSwitchContextUser()
{
  using (new Sitecore.Security.Accounts.UserSwitcher(@"extranet\John", true))
  {
    Xunit.Assert.Equal(@"extranet\John", Sitecore.Context.User.Name);
  }
}
```