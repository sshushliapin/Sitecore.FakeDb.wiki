In some cases you may want to create an item template first and only then add items based on this template.
It can be acheived using the following sample:

``` csharp
[Fact]
public void HowToCreateItemOnSpecificTemplate()
{
  Sitecore.Data.ID templateId = Sitecore.Data.ID.NewID;

  using (Sitecore.FakeDb.Db db = new Sitecore.FakeDb.Db
    {
      new Sitecore.FakeDb.DbTemplate("products", templateId) { "Name" },
      new Sitecore.FakeDb.DbItem("Apple") { TemplateID = templateId }
    })
  {
    Sitecore.Data.Items.Item item = db.GetItem("/sitecore/content/apple");

    Xunit.Assert.Equal(templateId, item.TemplateID);
    Xunit.Assert.NotNull(item.Fields["Name"]);
  }
}
```