Include files
-------------

Sitecore.FakeDb automatically includes configuration files located in the `<test_project>\App_Config\Include` folder. You can read more about the include files in the following post:  
[ALL ABOUT WEB.CONFIG INCLUDE FILES WITH THE SITECORE ASP.NET CMS | JOHN WEST | SITECORE BLOG](https://www.sitecore.net/learn/blogs/technical-blogs/john-west-sitecore-blog/posts/2011/05/all-about-web-config-include-files-with-the-sitecore-aspnet-cms.aspx).


Configuring NCrunch
-------------------

To run tests that require include files with [NCrunch](http://www.ncrunch.net/), in the `<test_project>.ncrunchproject` file set the following settings:

```xml
<CopyReferencedAssembliesToWorkspace>true</CopyReferencedAssembliesToWorkspace>
<AdditionalFilesToInclude>license.xml;App_Config\**.*</AdditionalFilesToInclude>
```

Read more about the configuration on the NCrunch [documentation](http://www.ncrunch.net/documentation/overview) website:
- [Additional Files To Include](http://www.ncrunch.net/documentation/reference_project-configuration_additional-files-to-include)
- [Copy Referenced Assemblies To Workspace](http://www.ncrunch.net/documentation/reference_project-configuration_copy-referenced-assemblies-to-workspace)
