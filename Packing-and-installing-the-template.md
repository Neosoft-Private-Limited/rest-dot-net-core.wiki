## Description
To install and use the template we first need to pack it in the NuGet package. For this, a .nuspec file should be created outside the root folder which is an XML file containing package-related information.

## Neosoft.Technologies.Templates.nuspec
[Reference file](https://github.com/NeoSOFT-Technologies/netcore3-1-template/blob/main/Neosoft.Technologies.Templates.nuspec)

* id: Should be as file name
* version: Should be incremented every time template is changed. Minor-Major versions pattern must be followed.
* files: Files to be excluded from the resulting solution created by using the template

```bash
<?xml version="1.0" encoding="utf-8"?>
<package xmlns="http://schemas.microsoft.com/packaging/2012/06/nuspec.xsd">
  <metadata>
    <id>Neosoft.Technologies.Templates</id>
    <version>2.0.3</version>
    <description>
      Template for creating an ASP.NET Core Solution with Clean Architecture
    </description>
    <authors>Neosoft Technologies</authors>
    <license type="expression">MIT</license>
    <packageTypes>
      <packageType name="Template" />
    </packageTypes>
  </metadata>
  <files>
    <file src="Content\**\*.*" exclude="Content\**\bin\**\*.*;Content\**\obj\**\*.*;Content\.vs\**" target="Content" />
  </files>  
</package>
```

## Install nuget cli windows
* Download nuget.exe for windows from [here](https://www.nuget.org/downloads)
* Move nuget.exe to C:\Users\user\AppData\Local\NuGet directory
* Add path C:\Users\user\AppData\Local\NuGet to the system environment variables

![Path variable](https://user-images.githubusercontent.com/80379995/176821312-826bd858-81fa-4348-acee-bd62751afd10.png)

##  Packing the template
Following command will create .nupkg file in C:\Packages\NuGet folder
```bash
nuget pack Neosoft.Technologies.Templates.nuspec -OutputDirectory C:\Packages\NuGet
```

## Installing the template locally
* Add local folder to NuGet sources to install local NuGet packages
```bash
nuget source add -Name LocalPackages -Source C:\Packages\NuGet
```
* Install local package
```bash
dotnet new --install Neosoft.Technologies.Templates.2.0.3.nupkg
```

## Testing the installed template
Follow instructions from [here](https://github.com/NeoSOFT-Technologies/rest-dot-net-core/wiki/Project-Setup#creating-project-using-cli) to create the solution using the installed template