This is the extension for the FakeDb framework that allows to deserialize data in tests.
Suggested and implemented by [Robin Hermanussen](https://github.com/hermanussen),
See more at [Unit testing with Sitecore.FakeDb and deserialized data](http://hermanussen.eu/sitecore/wordpress/2014/09/unit-testing-with-sitecore-fakedb-and-deserialized-data/).

In order to install the FakeDb.Serialization package run the following command 
in the NuGet Package Manager Console:

```powershell
PM> Install-Package Sitecore.FakeDb.Serialization
```

### How to deserialize an item
```csharp
[Fact]
public void HowToDeserializeItem()
{
  using (Sitecore.FakeDb.Db db = new Sitecore.FakeDb.Db
    {
      new Sitecore.FakeDb.Serialization.DsDbTemplate(
        "/sitecore/templates/Sample/Sample Item"),
      new Sitecore.FakeDb.Serialization.DsDbItem(
        "/sitecore/content/home", true)
    })
  {
    var home = db.GetItem("/sitecore/content/home");
    Assert.Equal("Sitecore", home["Title"]);
  }
}
```