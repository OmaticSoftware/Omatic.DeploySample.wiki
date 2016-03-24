This PowerShell script performs the following tasks listed below, logging all actions (by default) to the PowerShell script's folder in a file named "InstallLog.txt":

1. Searches for Windows registry for default CRM installation path (i.e. unnamed instance, if you have several CRM instances on a server see the "Script command-line arguments" for how to specify the target instance).
2. Unpacks "DeployFiles.zip" file to temporary folder ("%TEMP%\BBCRMCustomInstall" by default)
3. Searches for presence of "bbappfx\MSBuild\Custom\CustomizationUninstall.ps1" ([more info here](https://github.com/OmaticSoftware/Omatic.DeploySample/wiki/CustomizationUninstall.ps1), if it is found, runs it.
4. Copies customization files from unpacked "DeployFiles.zip" directory to their target directories:
    * BinDll files -> bbappfx\vroot\bin\custom
    * HtmlForms files -> bbappfx\vroot\browser\htmlforms
    * RevisionDll files -> bbappfx\MSBuild\Custom\RevisionDlls
    * SQL files -> bbappfx\MSBuild\Custom\SQL
    * SystemRole files -> bbappfx\MSBuild\Custom\SystemRole
    * MSBuild task files -> bbappfx\MSBuild\Custom\Tasks
    * Install support files ([Config.xml](https://github.com/OmaticSoftware/Omatic.DeploySample/wiki/Config.xml), [CustomInstall.proj](https://github.com/OmaticSoftware/Omatic.DeploySample/wiki/CustomInstall.proj-MSBuild-file), [CustomizationUninstall.ps1](https://github.com/OmaticSoftware/Omatic.DeploySample/wiki/CustomizationUninstall.ps1)) -> bbappfx\MSBuild\Custom
5. Run [CustomInstall.proj](https://github.com/OmaticSoftware/Omatic.DeploySample/wiki/CustomInstall.proj-MSBuild-file) MSBuild file to install customizations

## Command line arguments

The "CustomizationInstall.ps1" script accepts a few optional command line arguments:

* **LogFile** - Full path to file for logging.  Note this file will be appended to--it will not be deleted on subsequent runs.  Defaults to a file named "InstallLog.txt" in the folder containing the script.
* **InstanceName** - BB CRM instance name (for named CRM installations or multiple CRM installations).  Defaults to '' (i.e. blank), which is the default CRM installation.  
* **InstallWithRestore** - specify this switch to install with a database restore.
* **NoInstall** - specify this switch to NOT run the CustomInstall.proj MSBuild file.
* **NonInteractive** - specify this switch to bypass functionality that prompts the user for interaction.  This is intended for automated scenarios.





