# Feature Name
Adding Gateway associate/dissociate operations and list gateway status operation.

## Planned PowerShell Release Milestone
Next release to support gateway related operations for Azure Analysis Services.

## Service Release Details
Our service supporting gateway is already released for 3 months, customers are asking for powershell supports.

## Contact Information
> - Main developer contacts taiwu@microsoft.com (same alias for github)
> - PM contact jocaplan@microsoft.com
> - Other people who should attend a design review:athipp@microsoft.com, keshen@microsoft.com

## High Level Scenarios
Customer has a on-premis unified gateway that would like to associate with the Azure Analysis Services Instance.
Assuming the customer has Azure AS server named "test" under resource group "TestRG" with gateway named "testGateway"

Firstly, the customer will provide the name of the unified gateway that is pre-created azure resource.
Now that the customer try to create the server associated with the gateway by running:

	New-AzureRmAnalysisServices -ResourceGroup "TestRG" -Name "test" -GatewayName "testGateway" -Sku S0 ...

Or customer would like to set the gateway on already exists server by running:

	Set-AzureRmAnalysisServices -ResourceGroup "TestRG" -Name "test" -GatewayName "testGateway" ...

After association is completed, the customer would like to get the status of the gateway connected to the server by running:

	Get-AzureRmAnalysisServicesGatewayStatus -ResourceGroup "TestRG" -Name "test"

Since each Azure Analysis Service server could be associated upto 1 server, the gateway name is not required.
If the server is not associated with any gateway, the return message will state that it is not configured with any gateway.

If customer want to remove the gateway from the server, the following command will do the trick:

	Remove-AzureRmAnalysisServicesGateway -ResourceGroup "TestRG" -Name "test"

## Syntax changes

> ### New Cmdlet
### 1. Get-AzureRmAnalysisServicesGatewayStatus

`PS C:\> Get-AzureRmAnalysisServicesGatewayStatus [[-ResourceGroupName] <resourceGroupName>] [[-Name] <name>]`

if OK:	Live

or if there are any errors:
	A unified gateway is not associated with server <name>
	The Resource 'Microsoft.Web/connectionGateways/<gateway name>' under resource group '<resourceGroupName>' was not found.

### 2. Remove-AzureRmAnalysisServicesGateway

`PS C:\> Remove-AzureRmAnalysisServicesGateway [[-ResourceGroupName] <resourceGroupName>] [[-Name] <name>] [-PassThru]`
	
if OK: it will return the azure analysis services instance with gateway resource Id as empty.

> ### Changed cmdlet
Both the following cmdlets are adding new parameter GatewayName for gateway association.
Internally, the cmdlet will match the provided gateway name with the available gateway resource under user subscription in the same region.
If matched, the server will be created/update with the gateway, otherwise the operation will fail.

### # 1. New-AzureRmAnalysisServices

`PS C:\> New-AzureRmAnalysisServices [[-ResourceGroupName] <resourceGroupName>] [[-Name] <name>] ... [[-GatewayName] <gatewayName>]`

### # 2. Set-AzureRmAnalysisServices

`PS C:\> Set-AzureRmAnalysisServices [[-ResourceGroupName] <resourceGroupName>] [[-Name] <name>] ... [[-GatewayName] <gatewayName>]`

# Review Feedback

## General Comments
- Where are the other CRUD cmdlets for AnalysisServicesGateway?
- New and changed cmdlets should implement the piping scenarios for InputObject and ResourceID, see: https://github.com/Azure/azure-powershell/wiki/Piping-in-PowerShell#azure-powershell-piping-scenarios

### Get-AzureRmAnlysisServicesGatewayStatus
- Why is the 'Status' suffix necessary, why is this not simply Get-azureRmAnalysisServicesGateway?
- I would expect this cmdlet to return all details about a gateway, not just status
- Is it possible to list Gateways?
- Please provide sample output.  Output should be Table format by default, with all (and only) relevant data displayed
- Must implement ResourceId parameter set for use with generic cmdlets, see: https://github.com/Azure/azure-powershell/wiki/Piping-in-PowerShell#azure-powershell-piping-scenarios 

### Remove-AzureRmAnalysisServicesGateway
 - Must implement ShouldProcess
 - Must implement ResourceId and InputObject parameter sets, see: https://github.com/Azure/azure-powershell/wiki/Piping-in-PowerShell#azure-powershell-piping-scenarios