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

## **Review Comment** This should be singular (UserAccount).  What data is in a PSUserAccount, can it be represented by a simple type, or a couple of simple types? 
# NetworkConfiguration support on pools
## Syntax changes for New-AzureBatchPool

**old**:
N/A

**new**:
New-AzureBatchPool [...] [-NetworkConfiguration <PSNetworkConfiguration>]

## ** Review Comment** Where does ```PSNetworkConfiguration``` come from.  You should not take dependency on another module
# AuthenticationTokenSettings support on tasks
## Syntax changes for New-AzureBatchTask

**old**:
N/A

**new**:
New-AzureBatchTask [...] [-AuthenticationTokenSettings <PSAuthenticationTokenSettings>]

## ** Review Comment (advisory)** It would be best to use a singular here, like AuthenticationTokenConfiguration

## ** Review Comment (question)** What information is represented in thsi type, and how does the user create it?  Is it possible to represent this with a few simple parameters rather than oen complex one?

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

## ** Review Comment** How does a user create this type?  Can it be represented as a simpls parameter or a small set of simple parameters?  It is a pattern we try to avoid to require creating objects in memory before executing a cmdlet
# Container support on tasks
## Syntax changes for New-AzureBatchTask

**old**:
N/A

**new**:
New-AzureBatchTask [...] [-ContainerSettings <PSTaskContainerSettings>]

## ** Review Comment** How does a user create this type?  Can it be represented as a simpls parameter or a small set of simple parameters?  It is a pattern we try to avoid to require creating objects in memory before executing a cmdlet

## ** Review Comment (advisory)** It would be best to use a singular here, like ContainerConfiguration
# OutputFile support on tasks
## Syntax changes for New-AzureBatchTask

**old**:
N/A

**new**:
New-AzureBatchTask [...] [-OutputFiles <PSOutputFile[]>]

## ** Review Comment** This parameter name must be singular.  Also, same complex type question, what is a PSOutPutFile, how is it more complex than a filename or path? 

# PSCloudPool ResizeError is now a collection ResizeErrors
## High Level Scenarios
 * More than 1 error can occur now.
 
## Syntax changes for Get-AzureBatchPool
**old**:

`public PSResizeError ResizeErrors { get; }`
**new**:

`public IReadOnlyList<PSResizeError> ResizeErrors`