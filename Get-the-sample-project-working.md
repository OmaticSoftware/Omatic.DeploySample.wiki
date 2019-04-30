## Download the sample solution

If you have Git installed (in particular see [GitHub for Visual Studio](https://visualstudio.github.com/)) you can clone the project from this repository.  Alternatively, you can download a copy of everything in source control from [this project's home page](https://github.com/OmaticSoftware/Omatic.DeploySample) via the "Download ZIP" button to the upper right of list of files.

## Build the solution

_This was built and tested with Visual Studio 2017 and BB CRM 4.0 SP19, please log an [issue](https://github.com/OmaticSoftware/Omatic.DeploySample/issues) if you run into problems with other versions._

After downloading and opening the solution in Visual Studio, build the solution (via Build->Build Solution).  If the build does not succeed feel free to log an [issue](https://github.com/OmaticSoftware/Omatic.DeploySample/issues) outlining the problem.  Assuming the build succeeds, go to the "Omatic.Deploy" project folder (right-click on "Omatic.Deploy" in Solution Explorer and select "Open Folder in File Explorer").  In the output folder (bin/Debug by default) there should be a file named "OmaticCustomizationPackage_1.0.0.0.zip".

## Unpack the customization package

After copying the "OmaticCustomizationPackage_1.0.0.0.zip" file to a folder in your target environment, extract the files to a folder.  

## Run CustomizationInstall.ps1

_This script was built and tested using PowerShell 4.0 (included with Windows 8.1+ and Windows Server 2012 R2+).  PowerShell 5.0 or greater should work fine, but if you have an earlier version you will need to [install PowerShell 4.0](http://social.technet.microsoft.com/wiki/contents/articles/21016.how-to-install-windows-powershell-4-0.aspx)_

Note your Windows environment must be configured to allow script execution--see (this page)[https://github.com/OmaticSoftware/Omatic.DeploySample/wiki/CustomizationInstall.ps1---ExecutionPolicy-and-Alternatives]  for more information on allowing script execution and alternatives if you choose not to allow this in your installation environment.

There is a file named "CustomizationInstall.ps1" included with the contents extracted from CustomizationPackage.zip .  To run "CustomizationInstall.sp1", the recommendation is to execute via PowerShell prompt  (be sure to include a ".\" prefix if you're already in the script's folder):

![PowerShell command](https://raw.githubusercontent.com/OmaticSoftware/Omatic.DeploySample/master/Docs/PS_ExecuteCustomizationInstall.png)

You will typically want to run this via PowerShell command prompt as an administrator because the script copies files to your Blackbaud installation folder, which typically requires admin-level permissions.

If you don't provide a "-InstanceName" parameter on the command line, you will be prompted for one.  This should reflect the name of the BBCRM instance, for environments with multiple instances installed.  Leave blank for the default instance.

After installing customizations and configurations, by default the MSBuild window will pause and wait for user input so an end-user can verify successful installation or review error messages, if necessary:

![MsBuild pause](https://raw.githubusercontent.com/OmaticSoftware/Omatic.DeploySample/master/Docs/PS_MSBuildPause.png)

To verify installation you should be able to open BB CRM and view a new functional area "Omatic Deploy Sample":

![New functional area](https://raw.githubusercontent.com/OmaticSoftware/Omatic.DeploySample/master/Docs/CRM_CustomizationFA.png)