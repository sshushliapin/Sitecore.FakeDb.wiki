Sitecore FakeDb can be used with AutoFixture.

## Using a new Db instance in tests

```csharp
[Theory, AutoData]
public void EmptyDbSample(Db db)
{
  // arrange
  db.Add(new DbItem("home"));

  // act & assert
  db.GetItem("/sitecore/content/home").Should().NotBeNull();
}
```