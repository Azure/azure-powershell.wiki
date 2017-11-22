# Addons Powershell

## Planned PowerShell Release Milestone
December 2017
## Service Release Details
This is an Embargoed Preview. The service is expected to release in Jan 2017.
## Contact Information
> - Main developer contacts

Raj Shah - shahraj@microsoft.com (github - rajshah11)

Sendhil Panchadsaram - sepancha@microsoft.com
> - PM contact [email + github alias] 
> - Other people who should attend a design review [email]

vasanthc@microsoft.com

## High Level Scenarios
- AddonsRP aims to provide third-party services for resources within Azure. The first third-party service to be provided is VM support for Ubuntu VMs by Canonical. Here, the users can buy any one of the 3 support plan types - Essentials, Standard and Advanced (in order of the comprehensiveness of support) at a subscription level basis.

Users can do the following using Powershell - 
- Add (Purchase) Support Plan with SupportPlanType as the input 
- Remove a Support Plan with SupportPlanType as the input
- Update to another SupportPlanType
- Get the provisioning state for a given SupportPlanType

## Syntax changes
```
 PS C:\> Add-AzureRmAddon -SupportPlanType [Standard, Advanced or Essentials]

 SupportPlanType: Standard, Advanced or Essentials
 ProvisioningState: Purchasing, Upgrading or Downgrading
```
Provisioning is a long-running operation and the state changes to "Succeeded" typically in a few minutes. The user can check the state by running Get-AzureRmAddon with the corresponding SupportPlanType. Calling Add-AzureRmAddon with the same SupportPlanType can also be used to checked the state since Add is an idempotent operation
```
 PS C:\> Update-AzureRmAddon -SupportPlanType [Standard, Advanced or Essentials]
 SupportPlanType: Standard, Advanced or Essentials
 ProvisioningState: Purchasing, Upgrading or Downgrading
```
There is no difference in the Add and Update commands. However, we want to provide Update since it is a more intuitive keyword when the user wants to switch from one plan to another
```
 PS C:\> Remove-AzureRmAddon -SupportPlanType [Standard, Advanced or Essentials]
 SupportPlanType: Standard, Advanced or Essentials
 ProvisioningState: Cancelling or Not Found
```
This cancels the support plan. If the user enters a support plan type, which he/she does not have then it output "Not Found".
```
 PS C:\> Get-AzureRmAddon -SupportPlanType [Standard, Advanced or Essentials]
 SupportPlanType: Standard, Advanced or Essentials
 ProvisioningState: Succeeded, Purchasing, Cancelling, Upgrading, Downgrading or Not Found
```
Get provisioning state given the support Plan type.
```
PS C:\> Get-AzureRmAddon -SupportPlanType All or Get-AzureRmAddon
SupportPlanType: Standard
Enabled: True or False

SupportPlanType: Advanced
Enabled: True or False

SupportPlanType: Essentials
Enabled: True or False
```
We have another endpoint which gives the "Enabled" state for all three support plan types at once and hence, thought of adding this as well. "Enabled" implies that ProvisioningState is "Not Found". 

# We aim to release Powershell in the December cycle. I am almost done with the development and will be ready to push code soon after the design review is complete.Thanks!