# PowerShell Cmdlet Design Guidelines

## Table of Contents

- [What is a Cmdlet?](#what-is-a-cmdlet)
- [Sample Cmdlet](#sample-cmdlet)
- [Naming a Cmdlet](#naming-a-cmdlet)
- [Cmdlet Attributes](#cmdlet-attributes)
- [OutputType](#outputtype)
- [Parameter Conventions](#parameter-conventions)
- [Parameter Attributes](#parameter-attributes)
- [AsJob Parameter](#asjob-parameter)
- [Piping in PowerShell](#piping-in-powershell)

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
            // make changes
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
            // make changes
        }
    }
}
```

By default, `ShouldProcess` interacts with the cmdlet `ConfirmImpact` and the user's `$ConfirmPreference` setting to decide whether to prompt the user before continuing cmdlet processing. The `$ConfirmPreference` determines the level at which confirmation automatically occurs, and no prompt is shown. If the `ConfirmImpact` specified in a cmdlet is at or below the level of `$ConfirmPreference`, then processing occurs automatically without displaying a prompt. Since both `ConfirmImpact` and `$ConfirmPreference` are set by default to `Medium`, this means that, by default, no confirmation prompt is shown and the cmdlet executes normally.

PowerShell has several tools that allow users to explore and control what happens during execution of cmdlets, and this change in implementation allows them to use these tools.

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
            // make changes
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

For more information on piping, see the [Piping in PowerShell doc](https://github.com/Azure/azure-powershell/wiki/Piping-in-PowerShell).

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

For more information on piping, see the [Piping in PowerShell doc](https://github.com/Azure/azure-powershell/wiki/Piping-in-PowerShell).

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

### Argument Completers
PowerShell uses Argument Completers to provide tab completion for users.  At the moment, Azure PowerShell has two specific argument completers that should be applied to relevant parameters, and one generic argument completer that can be used to tab complete with a given list of values.  To test the completers, run a complete build after you have added the completers (``` msbuild build.proj ```) and ensure that the psm1 file (AzureRM.\<Service\>.psm1) has been added to the psd1 file found in src/Package/Debug/ResourceManager/AzureResourceManager/AzureRM.\<Service\>/AzureRM.\<Service\>.psd1 under "Root Module".

#### Resource Group Completer:
For any parameter that takes a resource group name, the ResourceGroupCompleter should be applied as an attribute.  This will allow the user to tab through all resource groups in the current subscription.
```cs
using Microsoft.Azure.Commands.ResourceManager.Common.ArgumentCompleters;
...
[Parameter(Mandatory = false, HelpMessage = "The resource group name")]
[ResourceGroupCompleter]
public string ResourceGroupName { Get; Set; }
```

#### Location Completer:
For any parameter that takes a location, the LocationCompleter should be applied as an attribute.  In order to use the LocationCompleter, you must input as an argument all of the Providers/ResourceTypes used by the cmdlet.  The user will then be able to tab through locations that are valid for all of the Providers/ResourceTypes specified.
```cs
using Microsoft.Azure.Commands.ResourceManager.Common.ArgumentCompleters;
...
[Parameter(Mandatory = false, HelpMessage = "The location of the resource")]
[LocationCompleter("Microsoft.Batch/operations")]
public string Location { Get; Set; }
```

#### Generic Argument Completer
For any parameter which you would like the user to tab through a list of suggested values (but you do not want to limit the users to only these values), the generic argument completer should be added.
```cs
using Microsoft.Azure.Commands.ResourceManager.Common.ArgumentCompleters;
...
[Parameter(Mandatory = false, HelpMessage = "The tiers of the plan")]
[PSArgumentCompleter("Basic", "Premium", "Elite")]
public string Tier { Get; Set; }
```

## AsJob Parameter

All long running operations must implement the -AsJob parameter, which will allow the user to create jobs in the background.  For more information about PowerShell jobs and the -AsJob parameter, read [this doc](https://docs.microsoft.com/en-us/powershell/azure/using-psjobs?view=azurermps-5.1.1).

To implement the -AsJob parameter, simply add the parameter to the end of the parameter list:
````
[Parameter(Mandatory = false, HelpMessage = "Run cmdlet in the background")]
public SwitchParameter AsJob { get; set; }
````
Once you add the parameter, please manually test that the job is created and successfully completes when the parameter is specified.  Additionally, please ensure that the help files are updated with this parameter.

To ensure that -AsJob is not broken in future changes, please add a test for this parameter. To update tests to include this parameter, use this pattern:
````
$job = Get-AzureRmSubscription -AsJob
$job | Wait-Job
$subcriptions = $job | Receive-Job
````



## Piping in PowerShell

Please view our document on [Piping in PowerShell](https://github.com/Azure/azure-powershell/wiki/Piping-in-PowerShell) for more information on how the pipeline works, samples of different scenarios, and the different scenarios of piping that Azure PowerShell requires.

For more information on piping, see the article ["Understanding the Windows PowerShell Pipeline"](https://msdn.microsoft.com/en-us/powershell/scripting/getting-started/fundamental/understanding-the-windows-powershell-pipeline).