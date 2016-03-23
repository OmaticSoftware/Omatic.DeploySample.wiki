## Post-build event

A [post-build event](https://msdn.microsoft.com/en-us/library/ms165412.aspx) is used to execute the [CustomPackage.proj](https://github.com/OmaticSoftware/Omatic.DeploySample/blob/master/Omatic.Deploy/CustomPackage.proj) MSBuild file, which packages up all files from the Config.xml file into a single archive.

![](https://raw.githubusercontent.com/OmaticSoftware/Omatic.DeploySample/master/Docs/VS_PostBuildEvent.png)
