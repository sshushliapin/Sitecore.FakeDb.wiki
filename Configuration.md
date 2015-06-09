Include files
-------------

Sitecore.FakeDb automatically includes configuration files located in the `<test_project>\App_Config\Include` folder. You can read more about the include files in the following post:  
[ALL ABOUT WEB.CONFIG INCLUDE FILES WITH THE SITECORE ASP.NET CMS | JOHN WEST | SITECORE BLOG](https://www.sitecore.net/learn/blogs/technical-blogs/john-west-sitecore-blog/posts/2011/05/all-about-web-config-include-files-with-the-sitecore-aspnet-cms.aspx).

### Adding include files to a Project

1. In a unit test project, create a new `App_Config\Include\MyUnitTests.config` file which contains the required configuration, for instance, the `MyApp.Enabled` setting:

  ```xml
  <?xml version="1.0" encoding="utf-8" ?>
  <configuration xmlns:patch="http://www.sitecore.net/xmlconfig/">
    <sitecore>
      <settings>
        <setting name="MyApp.Enabled" value="true" />
      </settings>
    </sitecore>
  </configuration>
  ```

2. In a unit test, read the setting using the regular `Sitecore.Configuration.Settings` class:

  ```csharp
  [Fact]
  public void ShouldReadMyAppEnabledSetting()
  {
    var enabled =
      Sitecore.Configuration.Settings.GetBoolSetting("MyApp.Enabled", false);
    Assert.True(enabled);
  }
  ```


### Configuring NCrunch

Starting from version [0.26.0](https://github.com/sergeyshushlyapin/Sitecore.FakeDb/releases/tag/v0.26.0) FakeDb supports Sitecore [include](https://www.sitecore.net/learn/blogs/technical-blogs/john-west-sitecore-blog/posts/2011/05/all-about-web-config-include-files-with-the-sitecore-aspnet-cms.aspx) files. [NCrunch](http://www.ncrunch.net/) uses a concept called [Workspaces](https://www.ncrunch.net/documentation/concepts_workspaces) which means all the files required to run a test must be copied to a workspace.

In order to run unit tests with [NCrunch](http://www.ncrunch.net/), in the `NCrunch Configuration` window, select the tests project and configure the following settings:

![](/sergeyshushlyapin/Sitecore.FakeDb/wiki/images/additional-files-to-include.png)
![](/sergeyshushlyapin/Sitecore.FakeDb/wiki/images/copy-referenced-assemblies-to-workspace.png)

In the result the `<test_project>.ncrunchproject` file should have the following settings:

```xml
<CopyReferencedAssembliesToWorkspace>true</CopyReferencedAssembliesToWorkspace>
<AdditionalFilesToInclude>license.xml;App_Config\**.*</AdditionalFilesToInclude>
```

> **Important**  

> You may need to restart NCrunch to apply the configuration changes

Read more about the configuration on the NCrunch [documentation](http://www.ncrunch.net/documentation/overview) website:
- [Additional Files To Include](http://www.ncrunch.net/documentation/reference_project-configuration_additional-files-to-include)
- [Copy Referenced Assemblies To Workspace](http://www.ncrunch.net/documentation/reference_project-configuration_copy-referenced-assemblies-to-workspace)