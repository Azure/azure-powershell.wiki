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
    - [What is a Cmdlet?](#what-is-a-cmdlet)
    - [Sample Cmdlet](#sample-cmdlet)
    - [Naming a Cmdlet](#naming-a-cmdlet)
    - [Cmdlet Attributes](#cmdlet-attributes)
    - [OutputType](#outputtype)
    - [Parameter Conventions](#parameter-conventions)
    - [Parameter Attributes](#parameter-attributes)    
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

## What is a Cmdlet?

A cmdlet is a lightweight command that is used in the Windows PowerShell environment.

How are they used in cooperation with Azure? From [docs.microsoft.com](https://docs.microsoft.com/en-us/powershell/azureps-cmdlets-docs/):

> _Azure PowerShell is a set of modules that provide cmdlets to manage Azure with Windows PowerShell. You can use the cmdlets to create, test, deploy, and manage solutions and services delivered through the Azure platform. In most cases, the cmdlets can be used for the same tasks as the Azure Portal, such as configuring cloud services, virtual machines, virtual networks, and web apps._

## Sample Cmdlet

Below is some of code from the cmdlet `Get-AzureRmSubscription`

```cs
namespace Microsoft.Azure.Commands.Profile
{
    [Cmdlet(VerbsCommon.Get, "AzureRmSubscription", DefaultParameterSetName = ListByIdInTenantParameterSet),
        OutputType(typeof(PSAzureSubscription))]
    public class GetAzureRMSubscriptionCommand : AzureRMCmdlet
    {
        public const string ListByIdInTenantParameterSet = "ListByIdInTenant";
        public const string ListByNameInTenantParameterSet = "ListByNameInTenant";

        [Parameter(ParameterSetName = ListByIdInTenantParameterSet, ValueFromPipelineByPropertyName = true, Mandatory = false)]
        public string SubscriptionId { get; set; }

        [Parameter(ParameterSetName = ListByNameInTenantParameterSet, ValueFromPipelineByPropertyName = true, Mandatory = false)]
        public string SubscriptionName { get; set; }

        [Parameter(ParameterSetName = ListByIdInTenantParameterSet, ValueFromPipelineByPropertyName = true, Mandatory = false)]
        [Parameter(ParameterSetName = ListByNameInTenantParameterSet, ValueFromPipelineByPropertyName = true, Mandatory = false)]
        public string TenantId { get; set; }

        public override void ExecuteCmdlet()
        {
			...
		}
    }
}
```

## Naming a Cmdlet

The following are naming conventions to keep in mind when coming up with a name for your cmdlet.

### Verb-Noun

Cmdlet names should follow the form _Verb-Noun_, where _Verb_ is a verb from the [list of approved PowerShell verbs](https://msdn.microsoft.com/en-us/library/ms714428(v=vs.85).aspx), and _Noun_ is a specific noun describing a resource within your service.

**Note**: _Noun_ must be prefixed with _AzureRm_

In addition to making the above changes, you will also need to add this alias in your `psd1` file in the list titled _AliasesToExport_.

### Specific Noun

From [Strongly Encouraged Development Guidelines](https://msdn.microsoft.com/en-us/library/dd878270(v=vs.85).aspx):

> _Nouns used in cmdlet naming need to be very specific so that the user can discover your cmdlets. Prefix generic nouns such as "server" with a shortened version of the product name. For example, if a noun refers to a server that is running an instance of Microsoft SQL Server, use a noun such as "SQLServer". The combination of specific nouns and the short list of approved verbs enable the user to quickly discover and anticipate functionality while avoiding duplication among cmdlet names._

### Singular Noun

Similar to parameters (mentioned below), avoid using plural nouns when naming cmdlets.

### Pascal Case

From [Strongly Encouraged Development Guidelines](https://msdn.microsoft.com/en-us/library/dd878270(v=vs.85).aspx):

> _Use Pascal case for cmdlet names. In other words, capitalize the first letter of the verb and all terms used in the noun. For example, "Clear-ItemProperty"._

### Cmdlet Alias

If you think there should be different ways to call your cmdlet (_e.g.,_ `Add-AzureRmAccount` and `Login-AzureRmAccount`, or `Add-AzureRmDataLakeAnalyticsDataSource` and `Add-AdlAnalyticsDataSource`), you can add an alias attribute to your cmdlet to allow for this functionality. 

```cs
[Cmdlet(VerbsCommon.Remove, "Foo")]
[Alias("Uninstall-Foo")]
public class RemoveFoo
{
    ...

    public override void ExecuteCmdlet()
    {
        if (ShouldProcess(target, actionMessage))
        {
            // do cmdlet work
        }
    }
}
```

## Cmdlet Attributes

The following are attributes of a cmdlet that may appear in your cmdlets.

### SupportsShouldProcess

From [Cmdlet Attribute Declaration](https://msdn.microsoft.com/en-us/library/system.management.automation.cmdletcommonmetadataattribute.supportsshouldprocess(v=vs.85).aspx):

> _All commands that change the system should include the **SupportsShouldProcess** keyword when declaring the attribute. If the ShouldProcess method returns true, the command should perform its action. If the ShouldProcess method returns false, the action should not be taken._
> 
> _If a command supports the ShouldProcess method, the **Confirm** and **WhatIf** parameters are added to the command by the Windows PowerShell runtime._

```cs
[Cmdlet(VerbsCommon.Remove, "Foo", SupportsShouldProcess = true)]
public class RemoveFoo
{
    ...

    public override void ExecuteCmdlet()
    {
        if (ShouldProcess(target, actionMessage))
        {
            // do cmdlet work
        }
    }
}
```

By default, `ShouldProcess` interacts with the cmdlet `ConfirmImpact` and the user's `$ConfirmPreference` setting to decide whether to prompt the user before continuing cmdlet processing. The `$ConfirmPreference` determines the level at which confirmation automatically occurs, and no prompt is shown. If the `ConfirmImpact` specified in a cmdlet is at or below the level of `$ConfirmPreference`, then processing occurs automatically without displaying a prompt. Since both `ConfirmImpact` and `$ConfirmPreference` are set by default to `Medium`, this means that, by default, no confirmation prompt is shown and the cmdlet executes normally.

PowerShell has several tools that allow suers ot explore and control what happens during execution of cmdlets, and this change in implementation allows them to use these tools.

Users who specify the `-Confirm` parameter on the command prompt will automatically be prompted for **any** call to `ShouldProcess`, and can decide whether to continue processing. Users can increase or decrease their `$ConfirmPreference` level to decide which kinds of changes will be confirmed automaticlaly without user interaction.

Users can specify the `-WhatIf` parameter to see all the `ShouldProcess` prompts that would occur during exeuction of a cmdlet, without actually making any changes.

Some cmdlets required additional confirmation. For example, if a cmdlet would destroy existing resources in some circumstances, the cmdlet might detect that condition and prompt the user to verify before continuing. Overwriting an existing resource during resource creation, overwriting a file when downloading data, deleting a resource that is currently in use, or deleting a container that contains additional resources are all example of this pattern. To implement additional confirmation, and allow scripts to opt out of additional prompts, the above pattern is enhanced with calles to `ShouldContinue()` and the `Force` parameter:

```cs
if (ShouldProcess(target, actionMessage))
{
    // do processing and check whether additional prompting is required

    if (Force || ShouldContinue(shouldContinueWarning, shouldContinueCaption))
    {
        // make change that required confirmation
    }
}
```

Notice that to _automatically skip prompts_ for such a cmdlet requires the user to supply the `Force` parameter.

```
Remove-Foo -Force
```

Also note that if you are unsure of the `$ConfirmPreference` setting int he current environment, you can skip both sets of prompts using the following:

```
Remove-Foo -Force -Confirm:$false
```

#### Additional Common Methods

The following method overloads were added to `AzurePSCmdlet`. Partners may use these methods to properly implement confirmation in the implementation of `ProcessRecord()`.

```cs
/// <summary>
/// Prompt for confirmation depending on the ConfirmImpact level. By default, no confirmation prompt occurs
/// unless ConfirmImpact > $ConfirmPreference. Guarding the actions of a cmdlet with this method will enable
/// to support -WhatIf and -Confirm parameters.
/// </summary>
/// <param name="processMessage">The change being made to the resource</param>
/// <param name="target">The resource that is being changed</param>
/// <param name="action">The action to perform if confirmed</param>
void ConfirmAction(string processMessage, string target, Action action);

/// <summary>
/// Guards execution of the given action using ShouldProcess and ShouldContinue. The optional useShouldContinue
/// predicate determines whether ShouldContinue should be called for this particular action (e.g., a resource
/// is being overwritten). By Default, only ShouldProcess will be executed unless useShouldContinue returns
/// true. Cmdlets that use this method overload must have a Force parameter. Guarding the actions of a
/// cmdlet with this method will enable the cmdlet to support -WhatIf and -Confirm parameters.
/// </summary>
/// <param name="force">Do not display a ShouldContinue prompt under any circumstances</param>
/// <param name="continueMessage">A user prompt to confirm the destructive change if useShouldContinue returns true</param>
/// <param name="processMessage">A description of the normal action performed by the cmdlet.</param>
/// <param name="target">The resource that is being changed</param>
/// <param name="action">The action to perform if confirmed</param>
/// <param name="useShouldContinue">A predicate indicating whether ShouldContinue should be invoked for this action</param>
void ConfirmAction(bool force, string continueMessage, string processMessage, string target, Action action, Func<bool> useShouldContinue);
```

### ConfirmImpact

From [Cmdlet Attribute Declaration](https://msdn.microsoft.com/en-us/library/system.management.automation.confirmimpact(v=vs.85).aspx):

> _Defines the impact level of the action performed by the cmdlet. For example, cmdlets may have a high, medium, or low risk of losing data._

Below are the possible `ConfirmImpact` values

| Member name          | Description                                                                                                    |
|----------------------|----------------------------------------------------------------------------------------------------------------|
| High   | This action is potentially highly "destructive" and should be confirmed by default unless otherwise specified. |
| Low   | This action only needs to be confirmed when the user has requested the low-impact changes must be confirmed.   |
| Medium | This action should be confirmed in most scenarios where confirmation is requested.                             |
| None  | There is never any need to confirm this action.                                                                |

```cs
[Cmdlet(VerbsCommon.Remove, "Foo", SupportsShouldProcess = true, ConfirmImpact = ConfirmImpact.Medium)]
public class RemoveFoo
{
    ...

    public override void ExecuteCmdlet()
    {
        if (ShouldProcess(target, actionMessage))
        {
            // do cmdlet work
        }
    }
}
```

### DefaultParameterSetName

From [Cmdlet Attribute Declaration](https://msdn.microsoft.com/en-us/library/ms714420(v=vs.85).aspx):

> _Optional named parameter. Specifies the default parameter set that the Windows PowerShell runtime attempts to use when it cannot determine which parameter set to use. Notice that this situation can be eliminated by making the unique parameter of each parameter set a mandatory parameter._

```cs
[Cmdlet(VerbsCommon.Remove, "Foo", DefaultParameterSetName = "ParameterSetTwo")]
public class RemoveFoo
{
    [Parameter(
        ParameterSetName = "ParameterSetOne",
        Mandatory = false)]
    public string ParameterOne { get; set; }

    [Parameter(
        ParameterSetName = "ParameterSetTwo",
        Mandatory = false)]
    public string ParameterTwo { get; set; }

    public override void ExecuteCmdlet()
    {
        ...
    }
}
```

In the example above, if `Remove-Foo` was called with no parameters, PowerShell wouldn't know whether to use `ParameterSetOne` or `ParameterSetTwo`; however, because `DefaultParameterSetName` is defined in this cmdlet, PowerShell will use `ParameterSetTwo`.

## OutputType

The `OutputType` attribute defines what type is returned by the cmdlet; an object of the specified type will be written to the pipeline. To do this, use the `WriteObject` method, and pass through the object that is to be returned.

```cs
[Cmdlet(VerbsCommon.Remove, "Foo"),
    OutputType(typeof(string))]
public class RemoveFoo
{
    ...

    public override void ExecuteCmdlet()
    {
        WriteObject("This string has been returned from Remove-Foo");
    }
}
```

If the cmdlet produces no output, it should implement a `PassThru` parameter.

## Parameter Conventions

The following are naming conventions to keep in mind when coming up with a name for your parameter.

### Standard Parameter Name

From [Strongly Encouraged Development Guidelines](https://msdn.microsoft.com/en-us/library/dd878270(v=vs.85).aspx):

> _Your cmdlet should use standard parameter names so that the user can quickly determine what a particular parameter means. If a more specific name is required, use a standard parameter name, and then specify a more specific name as an alias. For example, the `Get-Service` cmdlet has a parameter that has a generic name (**Name**) and a more specific alias (**ServiceName**). Both terms can be used to specify the parameter._

### Singular Noun

From [Strongly Encouraged Development Guidelines](https://msdn.microsoft.com/en-us/library/dd878270(v=vs.85).aspx):

> _Avoid using plural names for parameters whose value is a single element. This includes parameters that take arrays or lists because the user might supply an array or list with only one element._
>
>_Plural parameter names should be used only in those cases where the value of the parameter is always a multiple-element value. In these cases, the cmdlet should verify that multiple elements are supplied, and the cmdlet should display a warning to the user if multiple elements are not supplied._

### Pascal Case

From [Strongly Encouraged Development Guidelines](https://msdn.microsoft.com/en-us/library/dd878270(v=vs.85).aspx):

> _Use Pascal case for parameter names. In other words, capitalize the first letter of each word in the parameter name, including the first letter of the name. For example, the parameter name **ErrorAction** uses the correct capitalization._

### List of Options

From [Strongly Encouraged Development Guidelines](https://msdn.microsoft.com/en-us/library/dd878270(v=vs.85).aspx):

> _There are two ways to create a parameter whose value can be selected from a set of options._
> 
> - _Define an enumeration type (or use an existing type) that specifies the valid values. Then, use the enumeration type to create a parameter of that type._
> - _Add the **ValidateSet** attribute to the parameter declaration._

### SwitchParameter

From [Strongly Encouraged Development Guidelines](https://msdn.microsoft.com/en-us/library/dd878270(v=vs.85).aspx):

> _If your parameter takes only **true** or **false**, definie the parameter as type **SwitchParameter**. A switch parameter is treated as **true** when it is specified in a command. If the parameter is not included in a  command, Windows PowerShell considers the value of the parameter to be **false**. Do not define Boolean parameters._

### Consistent Parameter Types

From [Strongly Encouraged Development Guidelines](https://msdn.microsoft.com/en-us/library/dd878270(v=vs.85).aspx):

> _When the same parameter is used by multiple cmdlets, always use the same parameter type. For example, if the **Process** parameter is an **Int16** type for one cmdlet, do not make the **Process** parameter for another cmdlet a **UInt16** type._

### Support Parameter Sets

From [Strongly Encouraged Development Guidelines](https://msdn.microsoft.com/en-us/library/dd878270(v=vs.85).aspx):

> _A cmdlet is intended to accomplish a single purpose. However, there is frequently more than one way to describe the operation or the operation target. For example, a process might be identified by its name, by its identifier, or by a process object. The cmdlet should support all the reasonable representations of its targets. Normally, the cmdlet satisfies this requirement by specifying sets of parameters (referred to as parameter sets) that operate together. A single parameter can belong to any number of parameter sets._
> 
> _When you specify parameter sets, set only one parameter in the set to **ValueFromPipeline**._
> 
> _When parameter sets are used, the default parameter set is defined by the **Cmdlet** attribute. The default parameter set should include the parameters most likely to be used in an interactive Windows PowerShell session._

## Parameter Attributes

### Mandatory

_**Parameters should be explicitly marked as Mandatory or not**_

From [Parameter Attribute Declaration](https://msdn.microsoft.com/en-us/library/ms714348(v=vs.85).aspx):

> _Optional named parameter. **True** indicates the cmdlet parameter is required. If a required parameter is not provided when a cmdlet is invoked, Windows PowerShell prompts the user for a parameter value. The default is **false**._

```cs
[Parameter(Mandatory = false)]
public string Foo { get; set; }
```

**Note**: the _Mandatory_ attribute can be used when you have multiple parameter sets to make sure the unique parameter within each parameter set is provided, helping with any ambiguity.

### ParameterSetName

From [Parameter Attribute Declaration](https://msdn.microsoft.com/en-us/library/ms714348(v=vs.85).aspx):

> _Optional named parameter. Specifies the parameter set that this cmdlet parameter belongs to. If no parameter set is specified, the parameter belongs to all parameter sets._

```cs
[Parameter(ParameterSetName = "ParameterSetFoo", Mandatory = false)]
public string Foo { get; set; }
```

### Position

From [Parameter Attribute Declaration](https://msdn.microsoft.com/en-us/library/ms714348(v=vs.85).aspx):

> _Optional named parameter. Specifies the position of the parameter within a Windows PowerShell command._

The position attribute allows the user to pass through a value to a given a parameter without having to call the parameter name. For example, if the parameter in the following cmdlet

```cs
[Cmdlet(VerbsCommon.Remove, "Foo")]
public class RemoveFoo
{
    [Parameter(Mandatory = true)]
    public string Foo { get; set; }

    public override void ExecuteCmdlet()
    {
        ...
    }
}
```

was changed to 

```cs
[Parameter(Position = 0, Mandatory = true)]
public string Foo { get; set; }
```

Then the command would change from

```
Remove-Foo -Foo "name"
```

to

```
Remove-Foo "name"
```

**Note**: only use the position attribute on parameters when the parameter set will contain at most four parameters. This will make it easier for users to remember the order of the parameters they are using for your cmdlet.

### ValueFromPipeline

From [Parameter Attribute Declaration](https://msdn.microsoft.com/en-us/library/ms714348(v=vs.85).aspx):

> _Optional named parameter. **True** indicates that the cmdlet parameter takes its value from a pipeline object. Specify this keyword if the cmdlet accesses the complete object, not just a property of the object. The default is **false**._

If we had two cmdlets `Get-Foo` and `Remove-Foo`, defined as follows

```cs
[Cmdlet(VerbsCommon.Get, "Foo"),
    OutputType(typeof(PSFooObject))]
public class GetFoo
{
    [Parameter(Mandatory = false)]
    public string Foo { get; set; }
	
	public override void ExecuteCmdlet()
	{
        ...
    }
}
```

```cs
[Cmdlet(VerbsCommon.Remove, "Foo")]
public class RemoveFoo
{
    [Parameter(ValueFromPipeline = true, Mandatory = false)]
    public PSFooObject Foo { get; set; }

    public override void ExecuteCmdlet()
    {
        ...
    }
}
```

we could then execute the following command:

```
Get-Foo -Foo "name" | Remove-Foo
```

The `PSFooObject` that is received from `Get-Foo` can then be passed through the pipeline to `Remove-Foo` as the `Foo` parameter.

For more information on piping, see the [Understanding Piping](#understanding-piping) section.

### ValueFromPipelineByPropertyName

From [Parameter Attribute Declaration](https://msdn.microsoft.com/en-us/library/ms714348(v=vs.85).aspx):

> _Optional named parameter. **True** indicates that the cmdlet parameter takes its value from a property of a pipeline object that has either the same name or the same alias as this parameter. For example, if the cmdlet has a **Name** parameter and the pipeline object also has a **Name** property, the value of the **Name** property is assigned to the **Name** parameter of the cmdlet. The default is **false**._

```cs
[Cmdlet(VerbsCommon.Set, "Foo")]
public class SetFoo
{
    [Parameter(ValueFromPipelineByPropertyName = true, Mandatory = false)]
    public string Name { get; set; }

    [Parameter(ValueFromPipelineByPropertyName = true, Mandatory = false)]
    public string ResourceGroup { get; set; }

    public override void ExecuteCmdlet()
    {
        ...
    }
}
```

For more information on piping, see the [Understanding Piping](#understanding-piping) section.

### HelpMessage

_**Parameters should always include the HelpMessage attribute.**_

From [Parameter Attribute Declaration](https://msdn.microsoft.com/en-us/library/ms714348(v=vs.85).aspx):

> _Optional named parameter. Specifies a short description of the parameter. Windows PowerShell displays this message when a cmdlet is run and a mandatory parameter is not specified._

```cs
[Cmdlet(VerbsCommon.Remove, "Foo")]
public class RemoveFoo
{
    [Parameter(Mandatory = false, HelpMessage = "The PSFooObject to remove.")]
    public PSFooObject Foo { get; set; }

    public override void ExecuteCmdlet()
    {
        ...
    }
}
```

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