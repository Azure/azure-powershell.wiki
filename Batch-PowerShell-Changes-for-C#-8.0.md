# Planned PowerShell Release Milestone
November release (5.0.0?)

# Service Release Details
The service has already been released for all the features below

# Contact Information
## Developer contacts
- matthchr
- darylmsft
- xingwu1


## PM contacts
Same as above

## Other people who should be involved in a design review


# Get-NodeFile -Name is now -Path
## Syntax changes

**old**:
Get-AzureBatchNodeFile [...] [[-Name] <String>]

**new**:
Get-AzureBatchNodeFile [...] [[-Path] <String>]

This is aliased to support -Name still, so it's nonbreaking.

This also impacts: Get-AzureBatchNodeFileContent, Remove-AzureBatchNodeFile

# SecureString changes
## Syntax changes for New-AzureBatchCertificate

**old**:
New-AzureBatchCertificate [...] [-Password <String>]

**new**:
New-AzureBatchCertificate [...] [-Password <SecureString>]

This also impacts: New-AzureBatchComputeNodeUser, Set-AzureBatchComputeNodeUser

This was done at the request of the Azure Powershell team.

# Low Priority support
## High Level Scenarios
 * Instead of supporting only "dedicated" nodes, Batch now supports both "Dedicated" and "Low-Priority"
 * Piping: n/a since there's not a new cmdlet
## Syntax changes for New-AzureBatchPool

**old**:
New-AzureBatchPool [...] [-TargetDedicated <Int32>]

**new**:
New-AzureBatchPool [...] [-TargetDedicatedComputeNodes <Int32>] [-TargetLowPriorityComputeNodes <Int32>]

This also impacts: Start-AzureBatchPoolResize

`TargetDedicatedComputeNodes` has an alias back to `TargetDedicated`

# UserAccounts support on pools
## Syntax changes for New-AzureBatchPool

**old**:
N/A

**new**:
New-AzureBatchPool [...] [-UserAccounts <PSUserAccount[]>]

## **Review Comment** 

This should be singular (UserAccount).  What data is in a PSUserAccount, can it be represented by a simple type, or a couple of simple types?

**matthchr**: Why should this be singular? It takes an array, thus it should be plural right? As for what is in a userAccount, it has the following properties:
 - Enum elevation level
 - string name
 - string password
 - Complex type `PSLinuxUserConfiguration`, which has the following properties:
   - int uid
   - int gid
   - string ssh key

So it's 6 properties total, and there can be more than 1 of them.

# NetworkConfiguration support on pools
## Syntax changes for New-AzureBatchPool

**old**:
N/A

**new**:
New-AzureBatchPool [...] [-NetworkConfiguration <PSNetworkConfiguration>]

## ** Review Comment**

Where does ```PSNetworkConfiguration``` come from.  You should not take dependency on another module

**matthchr**: It is our type, not another modules.

# AuthenticationTokenSettings support on tasks
## Syntax changes for New-AzureBatchTask

**old**:
N/A

**new**:
New-AzureBatchTask [...] [-AuthenticationTokenSettings <PSAuthenticationTokenSettings>]

## ** Review Comment (advisory)**

It would be best to use a singular here, like AuthenticationTokenConfiguration

**matthchr**: I actually agree with you, or at least see your point here (Settings sounds like it might be a collection or something), but this matches the name we use in all of the SDKs, and the other CLI as well. I don't think it's worth changing here since it would create a discrepancy between them. This is the sort of thing that should be brought up at the Swagger review level -- it's kinda too late for us to change this name now unless we want to mismatch in our SDKs, and given that multiple people interact with customers and tell them to look for things with particular names, mismatching between SDKs can be really problematic because we have somebody say "Go find the `AuthenticationTokenSettings` parameter... and it's not there because it's called something else instead.

## ** Review Comment (question)** 

What information is represented in this type, and how does the user create it?  Is it possible to represent this with a few simple parameters rather than one complex one?

**matthchr**: Right now it only contains a single property `Access`. This is something we can probably change... let me talk with my teammates on this one.

# UserIdentity support on tasks
## High Level Scenarios
 * Instead of `RunElevated` (a boolean), users can now specified complex details about the accounts which their tasks run in, including `scope` and `elevationLevel`.
   These are grouped in the `UserIdentity` property of all tasks.
 * Piping: n/a because there's not a new cmdlet

## Syntax changes for New-AzureBatchTask
**old**:
New-AzureBatchTask [...] [-RunElevated]

**new**:
New-AzureBatchTask [...] [-UserIdentity <PSUserIdentity>]

## ** Review Comment** 

How does a user create this type?  Can it be represented as a simple parameter or a small set of simple parameters?  It is a pattern we try to avoid to require creating objects in memory before executing a cmdlet

**matthchr**: They have to use `New-Object` I believe.

UserIdentity looks like this:
  - Complex parameter `PSAutoUserSpecification` which has:
    - Enum scope
    - Enum elevation level
  - string userName

This one feels somewhat borderline to me - `New-AzureBatchTask` already takes quite a few complex parameters, and to be honest it's just a complicated object [look at the cmdlet here](https://github.com/Azure/azure-powershell/blob/preview/src/ResourceManager/AzureBatch/Commands.Batch/Tasks/NewBatchTaskCommand.cs) (and this is before our current PR is merged) so I don't think there's really any way to avoid that. With that said... let me talk with my team about this one. 

# Container support on tasks
## Syntax changes for New-AzureBatchTask

**old**:
N/A

**new**:
New-AzureBatchTask [...] [-ContainerSettings <PSTaskContainerSettings>]

## ** Review Comment** 

How does a user create this type?  Can it be represented as a simpls parameter or a small set of simple parameters?  It is a pattern we try to avoid to require creating objects in memory before executing a cmdlet

**matthchr**: This type looks like this:
  - string ContainerRunOptions
  - string ImageName
  - Complex type `PSContainerRegistry`
    - string Password
    - string RegistryServer
    - string UserName

So its 5 parameters total. I don't think it makes sense to try to flatten this.

## ** Review Comment (advisory)** 

It would be best to use a singular here, like ContainerConfiguration

**matthchr**: Same response as last time this came up

# OutputFile support on tasks
## Syntax changes for New-AzureBatchTask

**old**:
N/A

**new**:
New-AzureBatchTask [...] [-OutputFiles <PSOutputFile[]>]

## ** Review Comment** 

This parameter name must be singular.  Also, same complex type question, what is a PSOutPutFile, how is it more complex than a filename or path? 

**matthchr**: Why must this be singular? It's a collection of items. This matches the pattern other parameters to this same cmdlet take, for example `ResourceFiles`, `Tasks`, `EnvironmentSettings`, _and_ that pattern makes sense. It is not an `OutputFile`, it's a collection of `OutputFile`s (hence the S).

As for what an `OutputFile` looks like, it's actually quite complex:
  - string FilePattern
  - Complex type `PSOutputFileUploadOptions`
    - Enum uploadCondition
  - Complex type `PSOutputFileDestination`
    - Complex type `Container`
      - string path
      - string containerUrl

This is maybe something we can improve in the cmdlet though. I'll speak with my team about it.

# PSCloudPool ResizeError is now a collection ResizeErrors
## High Level Scenarios
 * More than 1 error can occur now.
 
## Syntax changes for Get-AzureBatchPool
**old**:

`public PSResizeError ResizeErrors { get; }`
**new**:

`public IReadOnlyList<PSResizeError> ResizeErrors`