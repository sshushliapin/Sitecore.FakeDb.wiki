This is the extension for the FakeDb framework that allows to create
[NSubstitute](http://nsubstitute.github.io/) mocks using the Sitecore Factory:

```xml
<sitecore>
  <myEntity factory="nsubstitute" ref="MyProduct.IRepository, MyProduct" />
</sitecore>
```

> **Note**:  
> Please note that the `ref` attribute is used instead of `type`. 

In order to install the FakeDb.NSubstitute package run the following command 
in the NuGet Package Manager Console:

```powershell
PM> Install-Package Sitecore.FakeDb.NSubstitute
```
