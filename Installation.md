Sitecore FakeDb is available on [NuGet](https://www.nuget.org/packages/Sitecore.FakeDb/).
To install the framework:

1. Create a new `Class Library` project.
2. Run the following command in the NuGet Package Manager Console:

  ```powershell
  PM> Install-Package Sitecore.FakeDb
  ```
3. Add references to the following assemblies:

  ```
  Lucene.Net.dll
  Sitecore.Analytics.dll
  Sitecore.Kernel.dll
  Sitecore.Logging.dll
  Sitecore.Nexus.dll
  ```
4. Configure license.

### Applying the license file
There are several ways to configure the license:

- **Copy the `license.xml` file to the root of your tests project**  
  That is the default license file location, so no any additional changes in the `App.config` required.  

- **Modify the 'LicensePath' setting in the `App.config` file**  
  It allows to control the license file location, but requires merging the `App.config` when updating the FakeDb NuGet package.  

- **Add the `license.xml` as an existing file to the root of your tests project**  
  It allows to avoid modifying the `LicenseFile` setting in the `App.config` file and allows to run tests in [NCrunch](http://www.ncrunch.net/) without configuring the `Additional files to include` setting.


### Configuring NCrunch

https://github.com/sergeyshushlyapin/Sitecore.FakeDb/wiki/Configuration#configuring-ncrunch


### Updating
To upgrade the framework run the following command in the NuGet Package Manager Console:

```powershell
PM> Update-Package Sitecore.FakeDb
```

> **Important:**

> You should always overwrite the `App.config` file if requested. Otherwise important configuration changes might be lost.