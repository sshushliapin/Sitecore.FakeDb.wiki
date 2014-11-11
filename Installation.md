Sitecore FakeDb is available on NuGet.
To install the framework:

1. Create a new `Class Library` project.
2. Run the following command in the NuGet Package Manager Console:

  ```
  Install-Package Sitecore.FakeDb
  ```
3. Add references to the following assemblies:

  ```
  Lucene.Net.dll
  Sitecore.Kernel.dll
  Sitecore.Logging.dll
  Sitecore.Nexus.dll
  ```
4. Include the `license.xml` file into the project. This simple step allows to avoid modifying the `LicenseFile` setting in the `App.config` and allows to run tests in [NCrunch](http://www.ncrunch.net/) without configuring the `Additional files to include` setting.


### Updating
To upgrade the framework run the following command in the NuGet Package Manager Console:

```
Update-Package Sitecore.FakeDb
```

> **Important:**

> You should always overwrite the `App.config` file if requested. Otherwise important configuration changes might be lost.