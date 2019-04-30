This section breaks down the different components that make this work.  If you want to implement something similar in your own CRM solution, this section should serve as a reference for implementing the different parts.  

## OmaticSoftware.Deploy Visual Studio Project

The "OmaticSoftware.Deploy" project is responsible for packaging the customization components together along with the necessary pieces to deploy the customizations once they are in the target environment.

* [Project references](https://github.com/OmaticSoftware/Omatic.DeploySample/wiki/Project-references)
* [Post-build event](https://github.com/OmaticSoftware/Omatic.DeploySample/wiki/Post-build-event)
* [Config.xml](https://github.com/OmaticSoftware/Omatic.DeploySample/wiki/Config.xml)

## OmaticCustomizationPackage_[version].zip File

* [CustomizationInstall.ps1](https://github.com/OmaticSoftware/Omatic.DeploySample/wiki/CustomizationInstall.ps1)
* [DeployFiles.zip](https://github.com/OmaticSoftware/Omatic.DeploySample/wiki/DeployFiles.zip)

## Customization Installation

* [CustomInstall.proj MSBuild file](https://github.com/OmaticSoftware/Omatic.DeploySample/wiki/CustomInstall.proj-MSBuild-file)
* [CustomizationUninstall.ps1](https://github.com/OmaticSoftware/Omatic.DeploySample/wiki/CustomizationUninstall.ps1)