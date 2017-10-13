

# Feature Name : 
Disaster Recovery for Service Bus.  In the current release we are enabling DR for metadata, Full data DR will come in a future release.

## Planned PowerShell Release Milestone: 
November 2017

## Service Release Details:
-	Public Preview.
-	Expected service release date: 10/15/2017
## Contact Information:
-	Main Developer -sjkwak
-	PM  - ChristianWolf42
-	 

## High Level Scenarios: 

Customers want to minimize the disruption in operations caused by a regional failure in Azure due to a geo-disaster. A geo-disaster could be an earthquake, tsunami etc. Disaster recovery aims at recovering from loss of application functionality when disaster strikes. 
For instance, if an Azure region hosting your Service Bus namespace becomes unavailable, there would be a backup Service Bus namespace in another region, which takes over, so there is minimal disruption on the customer end.

-	Description of new functionality and Sample of end-to-end usage: 
  *  Configure your existing or new Service Bus namespaces for disaster recovery. Configuring means provisioning a backup Service  Bus namespace in a completely different Azure region.
  * After configuring, continue with normal usage of Service Bus in the primary namespace. The GeoDR feature will automatically sync all the metadata to the secondary Service Bus namespace.  This sync happens within a few minutes. The metadata here refers to queues, topics, subscriptions, rules and namespace as well as entity Authorization Rules.
  * In the event of a disaster that caused the primary Service Bus namespace to be unavailable. The user notices the disaster. He/she then must take mitigation action.
  * The Azure region (and the Service Bus namespace) is back up. If the data present in the Service Bus of the primary namespace before disaster struck is needed by the user, the user must use an explicit connection to the relevant Service Bus in the namespace and extract the data.
-	Piping scenarios / how these cmdlets are used with existing cmdlets  : need to discuss over review meeting.

GeoDR Draft is at \\v-Ajnava01\GeoDR_Help\GeoDRdraft.docx

Cmdlet Syntax:  

-	Creating a new Alias(Disaster Recovery configuration): 
  * New-AzureRmServiceBusDRConfigurations [-ResourceGroupName] <String> [-Namespace] <String> [-Name] <String> [-PartnerNamespace] <String> [-WhatIf] [-Confirm]
  * Description: The New- AzureRmServiceBusDRConfigurations cmdlet Creates a new Alias(Disaster Recovery configuration)
  * Example: New-AzureRmServiceBusDRConfigurations -ResourceGroupName "SampleResourceGroup" -Namespace "SampleNamespace_Primary" -Name "SampleDRCongifName" -PartnerNamespace "SampleNamespace_Secondary"

-	Retrieve Alias(Disaster Recovery configuration) : 
  * Get-AzureRmServiceBusDRConfigurations [-ResourceGroupName] <String> [-Namespace] <String> [[-Name] <String>]

  * Description: The Get-AzureRmServiceBusDRConfigurations Retrieves Alias(Disaster Recovery configuration) for primary or secondary namespace

  * Example: Get-AzureRmServiceBusDRConfigurations -ResourceGroupName "SampleResourceGroup" -Namespace "SampleNamespace_Primary" -Name "SampleDRCongifName"

-	Disabling the Disaster Recovery and stops replicating changes from primary to secondary namespaces
  * Set-AzureRmServiceBusDRConfigurationsBreakPairing [-ResourceGroupName] <String> [-Namespace] <String> [-Name] <String>

  * Description: The Set-AzureRmServiceBusDRConfigurationsBreakPairing cmdlet disables the Disaster Recovery and stops replicating changes from primary to secondary namespaces

  * Example: Set-AzureRmServiceBusDRConfigurationsBreakPairing -ResourceGroupName "SampleResourceGroup" -Namespace "SampleNamespace_Primary" -Name "SampleDRCongifName"
- Invoking Disaster Recovery failover and reconfigure the alias to point to the secondary namespace
  * Set-AzureRmServiceBusDRConfigurationsFailOver [-ResourceGroupName] <String> [-Namespace] <String> [-Name] <String>
  * Description: The Set-AzureRmServiceBusDRConfigurationsFailOver cmdlet envokes GEO DR failover and reconfigure the alias to point to the secondary namespace
  * Example: Set-AzureRmServiceBusDRConfigurationsFailOver -ResourceGroupName "SampleResourceGroup" -Namespace "SampleNamespace_Secondary" -Name "SampleDRCongifName"
- Deleting an Alias(Disaster Recovery configuration)
  * Remove-AzureRmServiceBusDRConfigurations [-ResourceGroupName] <String> [-Namespace] <String> [-Name] <String> [-WhatIf] [-Confirm]
  * Description: The Remove-AzureRmServiceBusDRConfigurations cmdlet deletes an Alias(Disaster Recovery configuration)
  * Example: Remove-AzureRmServiceBusDRConfigurations -ResourceGroupName "SampleResourceGroup" -Namespace "SampleNamespace_Secondary" -Name "SampleDRCongifName"

Location of the Help files : \\v-ajnava01\GeoDR_Help\ServiceBus
PR Link: https://github.com/Azure/azure-powershell/pull/4730

