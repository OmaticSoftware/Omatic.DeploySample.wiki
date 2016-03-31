The "CustomInstall.proj" file should be located in your CRM "bbappfx\MSBuild\Custom" folder and is used to run the customization installation process.  The [CustomizationInstall.ps1](https://github.com/OmaticSoftware/Omatic.DeploySample/wiki/CustomizationInstall.ps1) file will automatically execute this file, but it can also be manually executed (or executed by any other process that can start an MSBuild process).  

### Manual Execution
To manually execute the CustomInstall.proj MSBuild process open a command-prompt (preferably a Visual Studio command prompt to ensure "msbuild.exe" is in your path).  To run the file use the following command, where "[Target]" is replaced with a valid build target (see next section):

`msbuild.exe CustomInstall.proj /t:[Target]`

Since this is a standard MSBuild file, all [MSBuild command line arguments](https://msdn.microsoft.com/en-us/library/ms164311.aspx) are valid.

### Targets

[MSBuild targets](https://msdn.microsoft.com/en-us/library/ms171462.aspx) can be executed via the "/t:" command line argument.  For example, to execute the "Install" target you could use the following command:

`msbuild.exe CustomInstall.proj /t:Install`

Targets are specified in the [CustomInstall.proj](https://github.com/OmaticSoftware/Omatic.DeploySample/blob/master/Omatic.Deploy/CustomInstall.proj) file by <Target> tags.  The following targets are available:

* **Install** - this target only exists to call the following other targets: "LoadCustomizations", "LoadSystemRoles",  and "ExecuteSQL".
* **InstallWithRestore** - this target only exists to call the following other targets: "RestoreDB", "ConfigureDB", "CustomConfigureReportServer", and "Install"
* **RestoreDB** - performs the following steps:
    * If the “OverwriteDB” MSBuild property is set to “true”, sets target DB (using property “Platform_SQLServerDatabaseName”) to single user mode to kick out any active users that might prevent a DB restore.
    * Restores database using a combination of the MSBuild properties “Platform_SQLServerDatabaseName” for database name, “Platform_TemplateDBPath” for DB backup file path, “Platform_SQLServerDataPath” for DB data file restore path, “Platform_SQLServerLogPath” for DB log file restore path.
    * Changes DB owner to ‘sa’ (to avoid problems with using a domain account for DB owner)
* **ConfigureDB** 
    * Sets DB recovery model to “Simple” unless “UseFullRecoveryModel” MSBuild property is set to “true” (in which case it would be set to “Full”).  
    * Drops all Windows users and groups from newly restored DB.
    * Runs “AddUsers” bbAppFx.Config.exe task (adds correct database users)
    * If DB revisions are necessary on the newly restored DB, runs DB revisions.
    * Adds currently executing user as a CRM system admin.
* **ConfigureReportServer** - Runs “ConfigureReportServer” bbAppFx.Config.exe task.  Follows this with “ResetWebApp” bbAppFx.Config.exe task.
* **LoadCustomizations** - all revision and package files are pulled from [Config.xml](https://github.com/OmaticSoftware/Omatic.DeploySample/blob/master/Omatic.Deploy/Config.xml)
    * Runs “pre-customization” revisions ([more info on revisions here](https://www.blackbaud.com/files/support/guides/infinitydevguide/infsdk-developer-help.htm#../Subsystems/bbdw-developer-help/content/cochbbdwdatabaserevisions.htm%3FTocPath%3DBlackbaud%2520Data%2520Warehouse%7CBBDW%2520Database%2520Revisions%2520Extensions%7C_____0))
    * Loads catalog items
    * Runs “post-customization” revisions ([more info on revisions here](https://www.blackbaud.com/files/support/guides/infinitydevguide/infsdk-developer-help.htm#../Subsystems/bbdw-developer-help/content/cochbbdwdatabaserevisions.htm%3FTocPath%3DBlackbaud%2520Data%2520Warehouse%7CBBDW%2520Database%2520Revisions%2520Extensions%7C_____0))
* **LoadSystemRoles** - loads system role XML files.
* **ExecuteSQL** - executes SQL files.

### Properties/Items

The CustomInstall.proj file uses [MSBuild properties](https://msdn.microsoft.com/en-us/library/ms171458.aspx) and [MSBuild items](https://msdn.microsoft.com/en-us/library/ms171453.aspx) to determine values used when running targets.  These properties and items come from various places including:

- The BB CRM "BlackbaudPlatform.xml" file under the CRM "bbappfx\MSBuild" folder.
- The BB CRM "PlatformOptions.xml" file under the CRM "bbappfx\MSBuild" folder.
- The [Config.xml](https://github.com/OmaticSoftware/Omatic.DeploySample/blob/master/Omatic.Deploy/Config.xml) file
- A LocalConfig.xml file
- Command-line arguments passed in to msbuild.exe

To get a full list of properties and items used in the build process, use the "/v:diag" flag for msbuild.exe, for example:

`msbuild.exe CustomInstall.proj /v:diag`