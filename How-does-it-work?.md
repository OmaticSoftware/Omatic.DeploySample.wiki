## Omatic.Deploy Visual Studio Project

### Project references
The Omatic.Deploy project should have project references to ALL other projects in the solution.  

![](https://raw.githubusercontent.com/OmaticSoftware/Omatic.DeploySample/master/Docs/VS_ProjectReferences.png)

This ensures 2 things:

1. The Omatic.Deploy project is the last project to build (Visual Studio automatically orders project builds by dependency)
2. The outputs from other projects are in a known location.  This is ensured because, by default, Visual Studio will enable the "Copy Local" property for the project references, which results in outputs from the other projects (e.g. DLL assembly files) being copied to the Omatic.Deploy output folder.  

![](https://raw.githubusercontent.com/OmaticSoftware/Omatic.DeploySample/master/Docs/VS_ProjectRefCopyLocal.png)

## Post-build event

A [post-build event](https://msdn.microsoft.com/en-us/library/ms165412.aspx) is used to execute the [CustomPackage.proj](https://github.com/OmaticSoftware/Omatic.DeploySample/blob/master/Omatic.Deploy/CustomPackage.proj) MSBuild file, which packages up all files from the Config.xml file into a single archive.

![](https://raw.githubusercontent.com/OmaticSoftware/Omatic.DeploySample/master/Docs/VS_PostBuildEvent.png)

### Config.xml file

The [Config.xml](https://github.com/OmaticSoftware/Omatic.DeploySample/blob/master/Omatic.Deploy/Config.xml) file is what provides the packaging and deployment code with details on what is to be packaged and deployed.  A few important things to note from this file:

* MsBuild project file format - this file is an [MSBuild project file](https://msdn.microsoft.com/en-us/library/dd393574.aspx#BKMK_ProjectFile) used to hold [properties](https://msdn.microsoft.com/en-us/library/dd393574.aspx#BKMK_Properties) and [items](https://msdn.microsoft.com/en-us/library/dd393574.aspx#BKMK_Items) related to what to package and install.

* **PkgBinDll** - this [item](https://msdn.microsoft.com/en-us/library/ms171453.aspx) references a file to be deployed to the "bbappfx\vroot\bin\custom" folder.  The $(OutDir) property is passed in by the Omatic.Deploy build process, and since project references have been set up from Omatic.Deploy to all other projects, the outputs from all other projects should be in the $(OutDir) folder.  

* **PkgHtmlForms** - this [item](https://msdn.microsoft.com/en-us/library/ms171453.aspx) refers to HTML/CSS/JS files to be deployed to the "bbappfx\vroot\browser\htmlforms" folder.  Subdirectories are copied from the source "htmlforms" folders in the Visual Studio UI Model projects--e.g. if the source folder is "Omatic.DeploySample.UIModel\htmlforms\custom\OmaticDeploySampleAddDataForm.html", the "custom" subdirectory will be copied to "bbappfx\vroot\browser\htmlforms", resulting in a path of "bbappfx\vroot\browser\htmlforms\custom\OmaticDeploySampleAddDataForm.html".

