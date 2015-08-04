Sitecore FakeDb provides a list of [AutoFixture](https://github.com/AutoFixture/AutoFixture) [customizations](http://blog.ploeh.dk/2011/03/18/EncapsulatingAutoFixtureCustomizations/) allowing to instantiate Sitecore types. The code samples below demonstrate how it can be used with [AutoFixture.Xunit](http://blog.ploeh.dk/2010/10/08/AutoDataTheorieswithAutoFixture/).

### Resolve 'master' database
Always returns the `master` database instance.

```csharp
[Theory, AutoDbData]
public void ResolveMasterDatabaes(Database database)
{
  Xunit.Assert.NotNull(database);
  Xunit.Assert.Equal("master", database.Name);
}
```

### Create an 'Item' instance
Creates an instance of the `Sitecore.Data.Items.Item` type without fields.

```csharp
[Theory, AutoDbData]
public void CreateItemInstance(Item item)
{
  Xunit.Assert.NotNull(item);
}
```

### Create a 'DbItem' instance
Creates a new `Db` context and a `DbItem` instance without fields. The instance can be added to the database.

```csharp
[Theory, AutoDbData]
public void AddContentDbItem(Db db, DbItem item)
{
  db.Add(item);
  Xunit.Assert.NotNull(db.GetItem(item.ID));
}
```

### Create an empty item in the content tree
Creates an item without fields and add it to the `master` database automatically.

```csharp
[Theory, AutoDbData]
public void CreateContentItem([Content] Item item, Database database)
{
  var newItem = database.GetItem(item.ID);
  Xunit.Assert.NotNull(newItem);
}
```

### Create 'DbItem' in the content tree
Creates an item without fields and add it to the `master` database automatically.

```csharp
[Theory, AutoDbData]
public void CreateContentDbItem([Content] DbItem item, Database database)
{
  var newItem = database.GetItem(item.ID);
  Xunit.Assert.NotNull(newItem);
}
```

### Create an item based on a custom template
In the `master` database, creates a `root` item and `MyCustomTemplate` that contains the `Title` field. The template can be used to create new items.

``` csharp
[Theory, AutoDbData]
public void CreateItemBasedOnCustomTemplate(
  [Content] Item root,
  [Content] MyHomeTemplate template)
{
  // act
  var home = root.Add("home", new TemplateID(template.ID));
  using (new EditContext(home))
  {
    home["Title"] = "Welcome AutoFixture!";
  }

  // assert
  Xunit.Assert.Equal("Welcome AutoFixture!", home["Title"]);
}

public class MyHomeTemplate : DbTemplate
{
  public MyHomeTemplate()
  {
    this.Add("Title");
  }
}
```


## Getting started

1. Install [Sitecore.FakeDb.AutoFixture](https://www.nuget.org/packages/Sitecore.FakeDb.AutoFixture) extension:

   ```powershell
     PM> Install-Package Sitecore.FakeDb.AutoFixture
   ```

2. Install [xUnit.net](http://xunit.github.io/) 

   ```powershell
     PM> Install-Package xunit
   ```

3. Install [AutoFixture](https://github.com/AutoFixture/AutoFixture) with [xUnit.net](http://xunit.github.io/) data theories:

   ```powershell
     PM> Install-Package AutoFixture.Xunit2
   ```

4. Add the following two classes to your solution:

    ``` csharp
    internal class AutoDbDataAttribute : AutoDataAttribute
    {
      public AutoDbDataAttribute()
        : base(new Fixture().Customize(new AutoDbCustomization()))
      {
      }
    }
    ```

    ```csharp
    internal class ContentAttribute : CustomizeAttribute
    {
      public override ICustomization GetCustomization(ParameterInfo parameter)
      {
        return new ContentItemCustomization();
      }
    }
    ```