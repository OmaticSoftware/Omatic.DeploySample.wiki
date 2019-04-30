### Config.xml file

The [Config.xml](https://github.com/OmaticSoftware/OmaticSoftware.DeploySample/blob/master/OmaticSoftware.Deploy/Config.xml) file is what provides the packaging and deployment code with details on what is to be packaged and deployed.  A few important things to note from this file:

* MsBuild project file format - this file is an [MSBuild project file](https://msdn.microsoft.com/en-us/library/dd393574.aspx#BKMK_ProjectFile) used to hold [properties](https://msdn.microsoft.com/en-us/library/dd393574.aspx#BKMK_Properties) and [items](https://msdn.microsoft.com/en-us/library/dd393574.aspx#BKMK_Items) related to what to package and install.

* **PkgBinDll** - this [MSBuild item](https://msdn.microsoft.com/en-us/library/ms171453.aspx) references a file to be deployed to the "bbappfx\vroot\bin\custom" folder.  The $(OutDir) property is passed in by the OmaticSoftware.Deploy build process, and since project references have been set up from OmaticSoftware.Deploy to all other projects, the outputs from all other projects should be in the $(OutDir) folder.  

* **PkgHtmlForms** - this [MSBuild item](https://msdn.microsoft.com/en-us/library/ms171453.aspx) refers to HTML/CSS/JS files to be deployed to the "bbappfx\vroot\browser\htmlforms" folder.  Subdirectories are copied from the source "htmlforms" folders in the Visual Studio UI Model projects--e.g. if the source folder is "OmaticSoftware.DeploySample.UIModel\htmlforms\custom\OmaticDeploySampleAddDataForm.html", the "custom" subdirectory will be copied to "bbappfx\vroot\browser\htmlforms", resulting in a path of "bbappfx\vroot\browser\htmlforms\custom\OmaticDeploySampleAddDataForm.html".

* **PkgRevisionDll** - MSBuild item referring to revision DLLs.  These will be copied to "bbappfx\MSBuild\Custom\RevisionDlls".  More info on revisions is available at [bbdevnetwork.com](https://www.blackbaud.com/files/support/guides/infinitydevguide/infsdk-developer-help.htm#../Subsystems/bbdw-developer-help/content/conewwarehousestructurerevisionprocess.htm%3FTocPath%3DBlackbaud%2520Data%2520Warehouse|BBDW%2520Database%2520Revisions%2520Extensions|Database%2520Revisions%2520Process%2520for%2520BBDW%2520Database|_____0)

* **PkgSystemRole** - MSBuild item referring to system role XML files.  These will be copied to "bbappfx\MSBuild\Custom\SystemRoles".  More info on revisions is available at [bbdevnetwork.com](https://www.blackbaud.com/files/support/guides/infinitydevguide/infsdk-developer-help.htm#../Subsystems/bbdw-developer-help/content/conewwarehousestructurerevisionprocess.htm%3FTocPath%3DBlackbaud%2520Data%2520Warehouse|BBDW%2520Database%2520Revisions%2520Extensions|Database%2520Revisions%2520Process%2520for%2520BBDW%2520Database|_____0)

* **PkgSqlFile** - MSBuild item referring to SQL files to include.  These will be copied to "bbappfx\MSBuild\Custom\SQL".

* **CatalogItem** - MSBuild item referring to package file to load.  This item contains [item metadata](https://msdn.microsoft.com/en-us/library/ms171453.aspx?f=255&mspperror=-2147217396#Anchor_5) for "<SourceInfo>", which refers to the assembly file containing the package file.

* **PreRevisionAssembly** - MSBuild item referring to revision file to be loaded BEFORE customizations are loaded.

* **PostRevisionAssembly** - MSBuild item referring to revision file to be loaded AFTER customizations are loaded.

* **SystemRole** - MSBuild item referring to system role to load.

* **SqlParameters** - Optional parameters that will be replaced in any SQL script containing the parameter.  For example, a SQL script with a parameter "update dbo.SOMETABLE set VALUE = '$(SomeValue)'" will have '$(SomeValue)' replaced by the value 'ReplacementValue' if the following SqlParameters item is included (note $ sign must be escaped to avoid being treated as an MSBuild property):

`    <SqlParameters Include="true">`
      `<name>%24(SomeValue)</name>`
      `<value>ReplacementValue</value>`
    `</SqlParameters>`

* **SqlFile** - SQL file to be executed.  If there are any SqlParameters items, the values they contain will be replaced in the SQL files.