# Feature Name : 
Disaster Recovery for Event Hubs.  In the current release we are enabling DR for metadata, Full data DR will come in a future release.

# Planned PowerShell Release Milestone: 
November 2017

## Service Release Details:
-	Public Preview.
-	Expected service release date: 10/15/2017
## Contact Information:
-	Main Developer –  sjkwak
-	PM  - ShubhaVijayasarathy

## High Level Scenarios: 

Customers want to minimize the disruption in operations caused by a regional failure in Azure due to a geo-disaster. A geo-disaster could be an earthquake, tsunami etc. Disaster recovery aims at recovering from loss of application functionality when disaster strikes. 
For instance, if an Azure region hosting your Event Hubs service becomes unavailable, there would be a backup Event Hubs service in another region, which takes over, so there is minimal disruption on the customer end.

*	Description of new functionality and Sample of end-to-end usage: 
*	Configure your existing or new Event Hubs namespaces for disaster recovery. Configuring means provisioning a backup Event Hubs namespace in a completely different Azure region.
*	After configuring, continue with normal usage of Event Hubs in the primary namespace. The GeoDR feature will automatically sync all the metadata to the secondary Event Hubs namespace.  This sync happens within a few minutes. The metadata here refers to event hub names, consumer groups, partitions, throughput units, entities and properties that are associated with the namespace
*	When disaster strikes, the primary Event Hubs namespace is down. The user notices the disaster. He/she then must take mitigation action.
*	The Azure region (and the Event Hubs namespace) is back up. If the data present in the Event Hubs of the primary namespace before disaster struck is needed by the user, the user must use an explicit connection to the relevant Event Hubs in the namespace and extract the data.
  -	Piping scenarios / how these cmdlets are used with existing cmdlets  -  need to discuss over review meeting.

Cmdlet Syntax:                                                                                     

  -	Creating a new Alias(Disaster Recovery configuration): 
*	New-AzureRmEventHubDRConfigurations [-ResourceGroupName] <String> [-Namespace] <String> [-Name] <String> [-PartnerNamespace] <String> [-WhatIf] [-Confirm]
*	Description: The New-AzureRmEventHubDRConfigurations cmdlet Creates a new Alias(Disaster Recovery configuration)
*	Example: New-AzureRmEventHubDRConfigurations -ResourceGroupName "SampleResourceGroup" -Namespace "SampleNamespace_Primary" -Name "SampleDRCongifName" -PartnerNamespace "SampleNamespace_Secondary"
  -	Retrieve Alias(Disaster Recovery configuration) : 
*	Get-AzureRmEventHubDRConfigurations [-ResourceGroupName] <String> [-Namespace] <String> [[-Name] <String>]
*	Description: The Get-AzureRmEventHubDRConfigurations Retrieves Alias(Disaster Recovery configuration) for primary or secondary namespace

*	Example: Get-AzureRmEventHubDRConfigurations -ResourceGroupName "SampleResourceGroup" -Namespace "SampleNamespace_Primary" -Name "SampleDRCongifName"
  -	Disabling the Disaster Recovery and stops replicating changes from primary to secondary namespaces
*	Set-AzureRmEventHubDRConfigurationsBreakPairing [-ResourceGroupName] <String> [-Namespace] <String> [-Name] <String>
*	Description: The Set-AzureRmEventHubDRConfigurationsBreakPairing cmdlet disables the Disaster Recovery and stops replicating changes from primary to secondary namespaces
*	Example: Set-AzureRmEventHubDRConfigurationsBreakPairing -ResourceGroupName "SampleResourceGroup" -Namespace "SampleNamespace_Primary" -Name "SampleDRCongifName"

  -	Invoking Disaster Recovery failover and reconfigure the alias to point to the secondary namespace
*	Set-AzureRmEventHubDRConfigurationsFailOver [-ResourceGroupName] <String> [-Namespace] <String> [-Name] <String>
*	Description: The Set-AzureRmEventHubDRConfigurationsFailOver cmdlet envokes GEO DR failover and reconfigure the alias to point to the secondary namespace
*	Example: Set-AzureRmEventHubDRConfigurationsFailOver -ResourceGroupName "SampleResourceGroup" -Namespace "SampleNamespace_Secondary" -Name "SampleDRCongifName"
  -	Deleting an Alias(Disaster Recovery configuration)
*	Remove-AzureRmEventHubDRConfigurations [-ResourceGroupName] <String> [-Namespace] <String> [-Name] <String> [-WhatIf] [-Confirm]
*	Description: The Remove-AzureRmEventHubDRConfigurations cmdlet deletes an Alias(Disaster Recovery configuration)
*	Example: Remove-AzureRmEventHubDRConfigurations -ResourceGroupName "SampleResourceGroup" -Namespace "SampleNamespace_Secondary" -Name "SampleDRCongifName"

Location of the Help files : \\v-ajnava01\GeoDR_Help\EventHub
PR Link: https://github.com/Azure/azure-powershell/pull/4737
