Track 2 SDKs depend on Azure.Core. If your SDK requires a newer version of Azure.Core which Azure PowerShell is shipping with, take the following steps to  update it.

1. Download Azure.Core package of the desired version from [nuget](https://www.nuget.org/packages/Azure.Core/).
1. Unzip the *.nupkg file.
1. Copy `lib/netstandard2.0/Azure.Core.dll` to `azure-powershell/src/lib/NetCorePreloadAssemblies/` and `azure-powershell/src/lib/NetFxPreloadAssemblies`, replacing existing dlls.
1. Update the versions in `azure-powershell/src/lib/PreloadAssemblyInfo.json`.
1. Submit a pull request