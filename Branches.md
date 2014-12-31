The following code creates an item and specifies the branch id. It does not create a real branch.

```csharp
public void HowToSetBranchId()
{
  var branchId = Sitecore.Data.ID.NewID;

  using (var db = new Sitecore.FakeDb.Db
    {
      new Sitecore.FakeDb.DbItem("home") { BranchId = branchId }
    })
  {
    Sitecore.Data.Items.Item item = db.GetItem("/sitecore/content/home");

    // assert
    Xunit.Assert.Equal(branchId, item.BranchId);
  }
}
```