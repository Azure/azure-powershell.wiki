# Azure PowerShell Developer Guide

The Azure PowerShell Developer Guide was created to help with the development and testing of Azure PowerShell cmdlets. Here you will find information on how to set up your environment, create a new project, implement cmdlets, record and run tests, and more.

# Table of Contents

- [Prerequisites](#prerequisites)
- [Environment Setup](#environment-setup)
    - [GitHub Basics](#github-basics)
    - [Building the Environment](#building-the-environment)
    - [Running Tests](#running-tests)
- [Before Adding a New Project](#before-adding-a-new-project)
    - [.NET SDK](#net-sdk)
    - [Design Review](#design-review)
    - [Contact](#contact)
- [Setting Up a New Project](#setting-up-a-new-project)
    - [Getting Started](#getting-started)
    - [Updating the Installer](#updating-the-installer)
- [Creating Cmdlets](#creating-cmdlets)
    - [PowerShell Cmdlet Design Guidelines](#powershell-cmdlet-design-guidelines)  
    - [Enable Running PowerShell when Debugging](#enable-running-powershell-when-debugging)
        - [Importing Modules](#importing-modules)
    - [Adding Help Content](#adding-help-content)
- [Adding Tests](#adding-tests)
    - [Scenario Tests](#scenario-tests)
        - [Adding Scenario Tests](#adding-scenario-tests)
        - [Using Active Directory](#using-active-directory)
        - [Using Certificate](#using-certificate)
        - [AD Scenario Tests](#ad-scenario-tests)
        - [Recording/Running Tests](#recordingrunning-tests)
- [After Development](#after-development)
- [Misc](#misc)
    - [Understanding Piping](#understanding-piping)
	    - [Piping In](#piping-in)
	    - [Piping Out](#piping-out)
	- [Publish to PowerShell Gallery](#publish-to-powershell-gallery)

# Prerequisites

The following prerequisites should be completed before contributing to the Azure PowerShell repository:

- Install [Visual Studio 2015](https://www.visualstudio.com/downloads/)
- Install the latest version of [Git](https://git-scm.com/downloads)
- Install the latest version of [WiX](http://wixtoolset.org/releases/)
    - After installation, ensure that the path to "WiX Toolset\bin" has been added to your `PATH` environment variable
- Set the PowerShell [execution policy](https://technet.microsoft.com/en-us/library/ee176961.aspx) to **Unrestricted** for the following versions of PowerShell:
    - `C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe`
    - `C:\Windows\SysWOW64\WindowsPowerShell\v1.0\powershell.exe`
    
# Environment Setup

## GitHub Basics

If you don't have experience with Git and GitHub, some of the terminology and process can be confusing. [Here is a guide to udnerstanding the GitHub flow](https://guides.github.com/introduction/flow/) and [here is a guide to understanding the basic Git commands](https://services.github.com/on-demand/downloads/github-git-cheat-sheet.pdf).

To develop in the Azure PowerShell repository locally, you will first need to create your own fork. For more information on how to fork, click [here](https://guides.github.com/activities/forking/).

Once your fork of the Azure PowerShell repository has been created, you will need to clone your fork to your local machine. To do so, run the following command:

```
git clone https://github.com/<YOUR GITHUB USERNAME>/azure-powershell.git
```

You will now be able to create your own branches, commit changes, and push commits to your fork.

**Note**: we recommend adding the _Azure/azure-powershell_ repository to your list of tracked repositories in Git. This will allow you to easily pull changes from the Azure repository. To do this, run the following command:

```
git remote add upstream https://github.com/Azure/azure-powershell.git
```

Then, to pull changes from the **dev** branch in _Azure/azure-powershell_ into your local working branch, run the following command:

```
git pull upstream dev
```

## Building the Environment

After cloning the repository to your local machine, you want to ensure that you can build the environment. To do so, follow the below steps:

1. In the `tools` folder of the repository, double-click `PS-VSPrompt.lnk`
    - This will open up a terminal that acts as PowerShell and VS Developer Command Prompt
2. Run `Import-Module .\Repo-Tasks.psd1`
    - This will import a [module containing cmdlets and functions that help with miscellaneous environment tasks](https://github.com/Azure/azure-powershell/blob/dev/documentation/Repo-Tasks-Module.md)
3. Run the `Start-Build` cmdlet to do a full build of the project
    - This will build each of the individual projects in the repository

Alternatively, you can launch `VS Developer Command Prompt` (which is installed with Visual Studio) and run the following command (from the root of the repository) to do a full build:

```
msbuild build.proj
```

## Running Tests

With the same terminal open from the previous section, run the cmdlet `Invoke-CheckinTests` to run all of the tests in the project

Alternatively, you can launch `VS Developer Command Prompt` and run the following command (from the root of the repository) to run all of the tests:

```
msbuild build.proj /t:Test
```

# Before Adding a New Project

## .NET SDK

Before adding a new project to Azure PowerShell, you must have generated an [SDK for .NET](https://github.com/Azure/azure-sdk-for-net) using [AutoRest](https://github.com/Azure/autorest) for your service, and it must have been merged into the repository. 

For more information about on-boarding a new library in the SDK for .NET repository, click [here](https://github.com/Azure/azure-sdk-for-net#to-on-board-new-libraries).

## Design Review

Before development, you must meet with the Azure PowerShell team to have a design review for your proposed PowerShell cmdlets. This will allow the team to get an understanding of the type of the cmdlets you are planning on adding, as well as provide any additional information you will need during development.

## Contact

You must provide a contact (Microsoft alias + GitHub alias) on your team that will be responsible for handling issues with your SDK and cmdlets, as well as open source contributions to your code.

Also, you must have people on your team (who are involved with the SDKs) join the [Azure SDK slack channel](https://azuresdk.slack.com), and join the **adxsdkpartners** alias on idweb.

# Setting Up a New Project

## Getting Started

When adding a new ResourceManager project, please follow these guidelines:

- Add a new folder under `src/ResourceManager` that will have your service specific name. Use the same name that would be visible on the portal, and do not use generic names
- Under the newly created folder, create the corresponding cmdlets and test project, following the same naming convention in the `Resources` folder project
- The new code should depend on the `Commands.Common` projects only, and if there are other external dependencies coming from a project in old code, please contact the Azure PowerShell team to sort this out
- The project should not have a direct dependency on the Storage SDK - it should rely on `Commands.Common.Storage`
- The cmdlets code must follow the convenience client convention (check `Test-AzureResourceGroupTemplate` cmdlet source code) - meaning that the cmdlet source code file should have the minimum required business logic and should just call the convenience code
- The scenario tests should be added in `Commands.ScenarioTest` and follow the same convention that `Resources` have
- There is no need to have C# unit tests unless there is a need for deep testing a specific method in a class

## Updating the Installer

The installer should be updated whenever a library dependency is added/removed from your project module, or file paths are changed.

To regenerate the install wxi file, follow these steps:

- Ensure that the WiX tools bin folder is in your `PATH` environment variable
- Set the `AzurePSRoot` environment variable to the path of your locally cloned Azure PowerShell repository
    - `set AzurePSRoot=C:\<PATH_TO_REPO>\azure-powershell`
- Build the cmdlets
    - Follow the steps mentioned in [building the environment](#building-the-environment)
    - This builds both the cmdlets and the installer - if your changes have removed or renamed files previously contained in the installer, the installer build may fail. In this case, you can ignore installer build failures
-  Generate the new wxi file using the `generate.ps1` script
    - `powershell .\tools\installer\generate.ps1 <BUILD_CONFIG>`
    - `<BUILD_CONFIG>` is `DEBUG` or `RELEASE`, depending on which build configuration you are using
- Verify that the changes look correct uses `git diff`. Often times, unintended changes will happen if your repository is not clean; if this occurs, revert the changes made to the wxi file, commit all other changes, and use `git clean -xdf` to wipe out all untracked files from your local git repository

# Creating Cmdlets

## PowerShell Cmdlet Design Guidelines

Please check out the [PowerShell Cmdlet Design Guidelines](https://github.com/Azure/azure-powershell/wiki/PowerShell-Cmdlet-Design-Guidelines) page for more information on how to create cmdlets that follow the PowerShell guidelines.

## Enable Running PowerShell when Debugging

- Choose any project and set is as the startup project in Visual Studio
- Right-click on the project and select **Properties**
- Go to the **Debug** tab
- Under **Start Action**, pick _Start external program_ and type the PowerShell directory
    - For example, `C:\Windows\SysWOW64\WindowsPowerShell\v1.0\powershell.exe`

### Importing Modules

To import modules automatically when debug has started, follow the below steps:

- In the **Debug** tab mentioned previously, go to **Start Options**
- In _Command line arguments_, type the following command:
    - `-NoExit -Command "Import-Module <Full path of the module to import>"`
- For example, this command loads the module manifest
    - `-NoExit -Command "Import-Module <Path to AzureRM.SERVICE.psd1>\AzureRM.SERVICE.psd1`
- It's recommended to enable  verbose output
    - `-NoExit -Command "Import-Module <Path to AzureRM.Service.psd1>\AzureRM.Service.psd1;$VerbosePreference='Continue'"`

## Adding Help Content

All cmdlets that are created must have accompanying help that will be displayed when users execute the command `Get-Help <your cmdlet>`.

Azure PowerShell uses platyPS for generating help, and proves a set of cmdlets for generating markdown help files for each cmdlet, verifying the help, and converting the markdown files to the appropriate MAML format PowerShell help file.

For complete documentation, see [platyPS Help](https://github.com/Azure/azure-powershell/blob/dev/documentation/platyPSHelp-documentation.md) in the `documentation` folder.

# Adding Tests

## Scenario Tests

### Adding Scenario Tests

- Create a new class in either `Commands.ScenarioTests` or `Commands.SERVICE.Test`
    - If you are setting up a new project, add a reference to `Commands.ScenarioTests.Common`
    - If you are setting up a new project, set the post build event to the following:
        - `xcopy "$(SolutionDir)Package\$(ConfigurationName)\*.*" $(TargetDir) /Y /E`
    - Add a reference to any project that will be tested
- Create a ps1 file in the same folder that contains the actual tests ([see sample](https://github.com/Azure/azure-powershell/tree/dev/src/ResourceManager/Resources/Commands.Resources.Test/ScenarioTests))
    - Use `Assert-AreEqual x y` to verify that values are the same
    - Use `Asset-AreNotEqual x y` to verify that values are not the same
    - Use `Assert-Throws scriptblock message` to verify an exception is being thrown
    - Use `Assert-ThrowsContains scriptblock substring` to verify an exception is being thrown and contains a substring
    - Use `Asset-Env env[]` to verify environment variables
    - Use `Assert-True scriptblock` to verify that a script block returns true
    - Use `Assert-False scriptblock` to verify that a script block returns false
    - Use `Assert-Null object` to verify that an object is null
    - Use `Assert-NotNull object` to verify that an object is not null
    - Use `Assert-Exists path` to verify that a file exists
    - Use `Assert-AreEqualArray a1 a2` to verify that arrays are the same
- Add a private variable `EnvironmentSetupHelper helper` to the test class
- Set each test as an XUnit test that does the following:

```cs
// Enable undo functionality as well as mock recording
using (UndoContext context = UndoContext.Current)
{
    // Configure recordings
    context.Start(TestUtilities.GetCallingClass(), TestUtilities.GetCurrentMethodName());

    // See explanation below
    SetupManagementClients();

    // Specify either ResourceManager or ServiceManagement mode
    helper.SetupEnvironment(AzureModule.AzureResourceManager);

    // Add all ps1 files used in the test
    helper.SetupModules(AzureModule.AzureResourceManager, "ScenarioTests\\Common.ps1",
        "ScenarioTest\\" + this.GetType().Name + ".ps1");

    // Run actual test
    helper.RunPowerShellTest(scripts); 
}
```

### Using Active Directory (works for Resource Manager and Service Manager)

- Use the `Set-TestEnvironment` cmdlet from `Repo-Tasks.psd1` to setup your connection string
- Alternatively, you can set the following environment variables
    - `TEST_CSM_ORGID_AUTHENTICATION` is used for Resource Manager testing
    - `TEST_ORGID_AUTHENTICATION` is used for Service Manager testing
    - Both environment variables need to be set for the test framework to correctly work

> **Important!**
> 1. Be sure that you have set the `ExecutionPolicy` to `Unrestricted` on both 32-bit and 64-bit PowerShell environments, as mentioned in the [prerequisites](#prerequisites) at the top
> 2. When recording tests, if you are using a Prod environment, use ServicePrincipalName (SPN) and ServicePrincipalSecret. For more information on creating an SPN, click [here](https://docs.microsoft.com/en-us/azure/azure-resource-manager/resource-group-create-service-principal-portal).

### Using Certificate (works for Service Manager only)

- In an Azure Storage, create a new container called `testcredentials-production`
- Upload these three files there:
    - `default.publishsettings` - the publish settings file used in the tests
    - `environment.yml` - the environment variables you want to inject (click [here](https://en.wikipedia.org/wiki/YAML) for yml file format)
    - `variables.yml` - the PowerShell variables you want to inject
- On your machine, set these environment variables:
    - `AZURE_TEST_ENVIRONMENT=production`
    - `AZURE_STORAGE_ACCOUNT=<storage account name>`
    - `AZURE_STORAGE_ACCESS_KEY=<storage account key>`
- Run the scenario tests by executing the following command:
    - `msbuild build.proj /t:Scenariotest` 

### AD Scenario Tests

Create these environment variables for the AD scenario tests:

- `AZURE_LIVEID` should be UserId and Password for a valid LiveId account.
    - `AZURE_LIVEID=UserId=<user@hotmail.com>;Password=<Password>`
- `AZURE_ORGID_FPO` should be an orgid and password for an account that does not have any subscriptions or role assignments associated with it. It is supposed to be a foreign principal in your current tenant.
     - `AZURE_ORGID_FPO=UserId=<user@orgid.com>;Password=<Password>`
-  `AZURE_ORGID_ONE_TENANT_ONE_SUBSCRIPTION` should be an account that is in a single tenant and has access to the subscription managed by that AD tenant.
    - `AZURE_ORGID_ONE_TENANT_ONE_SUBSCRIPTION=UserId=<user@orgid.com>;Password=<Password>;SubscriptionId=<SubscriptionId>;AADAuthEndpoint=https://login.windows.net/`
- `AZURE_SERVICE_PRINCIPAL` should be a service principal - an application defined in the subscription's tenant - that has management access to the subscription (or at least to a resource group in the tenant)
    - `AZURE_SERVICE_PRINCIPAL=UserId=<UserGuid>;Password=<Password>;AADTenant=<TenantGuid>;SubscriptionId=<SubscriptionId>`

### Recording/Running Tests 

-  Use the `Set-TestEnvironment` cmdlet from `Repo-Tasks.psd1` to setup your connection string
- Run the test and make sure you got a generated JSON file that matches the test name in the bin folder under the `SessionRecords` folder
- Copy this `SessionRecords` folder and place it inside the test project
    - Inside Visual Studio, add all of the generated JSON files, making sure to change the "Copy to Output Directory" property for each one to "Copy if newer"
    -  Make sure that all of these JSON files appear in your `Commands.SERVICE.Test.csproj` file

# After Development

Once all of your cmdlets have been created and the appropriate tests have been added, you can open a pull request in the Azure PowerShell repository to have your cmdlets added for the next release. Please make sure to read [CONTRIBUTING.md](https://github.com/Azure/azure-powershell/blob/dev/CONTRIBUTING.md) for more information on how to open a pull request, clean up commits, make sure appropriate files have been added/changed, and more.

# Misc

## Understanding Piping

In PowerShell, cmdlets pipe objects between one another. Cmdlets should return objects, not text.

For example, if you use Azure PowerShell cmdlets, you can do the following

```
Get-AzureRmEnvironment | Remove-AzureRmEnvironment
```

`Get-AzureRmEnvironment` will return a set of Environment objects, and those objects will be piped to `Remove-AzureRmEnvironment`, where they will be removed one-by-one.

### Piping In

As long as the property names of the objects getting returned from `Get-AzureRmEnvironment` match those of `Remove-AzureRmEnvironment`, and the properties of `Remove-AzureRmEnvironment` are properly annotated with the [ValueFromPipeline](#valuefrompipeline) attribute, then piping between them works.

In this case, the implementation of `Get-AzureRmEnvironment` and `Remove-AzureRmEnvironment` includes a `Name` parameter, which is properly annotated as seen below:

```cs
[Parameter(Position = 0, Mandatory = false, ValueFromPipelineByPropertyName = true, HelpMessage = "The environment name.")]
public string Name { get; set; }
```

[ValueFromPipelineByPropertyName](#valuefrompipelinebypropertyname) instructs PowerShell to try to match any objects coming in from the pipeline by the property name and type. If it finds a match, then the value will be plugged in. Multiple properties can be annotated in this way.

### Piping Out

To pipe out, you use the cmdlet's `WriteObject` method. This will then write the objects out to the pipeline. Below is an example of how this is done for `Get-AzureRmEnvironment`:

```cs
public override void ExecuteCmdlet()
{
    var profileClient = new RMProfileClient(AzureRmProfileProvider.Instance.Profile);
    var result = profileClient.ListEnvironments(Name).Select(s => (PSAzureEnvironment)s).ToList();
    WriteObject(result, enumerateCollection: true);
}
```

For more information on piping, see the article ["Understanding the Windows PowerShell Pipeline"](https://msdn.microsoft.com/en-us/powershell/scripting/getting-started/fundamental/understanding-the-windows-powershell-pipeline).

## Publish to PowerShell Gallery

- To publish your module to the [official PowerShell gallery](http://www.powershellgallery.com/), or the test gallery site, contact the Azure PowerShell team
- To create a signed module package for local usage, use the [powershell-sign](http://azuresdkci.cloudapp.net/view/1-AzurePowerShell/job/powershell-sign/) job on Jenkins