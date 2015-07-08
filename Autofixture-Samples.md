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

## Using random item identifiers
```csharp
[Theory, AutoData]
public void DbWithSomeItemIds(Db db, ID id1, ID id2)
{
  // arrange
  db.Add(new DbItem("item 1", id1));
  db.Add(new DbItem("itrem 2", id2));

  // act & assert
  db.GetItem(id1).Should().NotBeNull();
  db.GetItem(id2).Should().NotBeNull();
}
```

**[WORK IN PROGRESS]**  
The following samples have not been released yet, but they are available in the `autofixture` branch.

### Generate a Sitecore item and add it to the default database
```csharp
[Theory, AutoDbData]
public void CreateContentItem([Content]Item item)
{
  // act
  var result = Database.GetDatabase("master").GetItem(item.ID);

  // assert
  result.Should().NotBeNull();
}
```

### Generate a db item and add it to the default database
```csharp
[Theory, AutoDbData]
public void CreateContentDbItem([Content]DbItem item)
{
  // act
  var result = Database.GetDatabase("master").GetItem(item.ID);

  // assert
  result.Should().NotBeNull();
}
```

### AutoDbData attrbute
``` csharp
internal class AutoDbDataAttribute : AutoDataAttribute
{
  public AutoDbDataAttribute()
    : base(new Fixture().Customize(new AutoDbCustomization()))
  {
  }
}
```