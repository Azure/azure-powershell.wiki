# Update Azure Analysis Services Set/New cmdlets for gateway associations.

## Planned PowerShell Release Milestone
May 2018

## Service Release Details
General Release

## Contact Information
> - Main developer contacts Tai-Yi Wu taiwu@microsoft.com
> - PM contact Josh Caplan jocaplan@microsoft.com

## High Level Scenarios
> Our services supports pulling data from on-premise database by associating a unified gateway with our server. The update of cmdlets only add the gateway resource ID as a parameter to do the association.
> The sample scenario: customer could set up their on-premise gateway and get the resource id from powershell, then with the updated cmdlet, he can create or update Analysis Services server so that our server can pull data from.

## Syntax changes

> ### New-AzureRmAnalysisServicesServer
> The diff of parameter is that the updated version has a new parameter <br>
 [[-GatewayResourceId] <String>]
Gateway resource Id for assocaite to an Analysis server
```yaml
Type: String
Parameter Sets: (All)
Aliases: 

Required: False
Position: Named
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

> ### Set-AzureRmAnalysisServicesServer
> The diff of parameter is that the updated version has two new parameter <br>
 [[-GatewayResourceId] <String>] and [-DisassociateGateway]
Gateway resource Id is the same as above.<br>
The DisassociateGateway parameter is a switchparameter as the following:

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases: 

Required: False
Position: Named
Default value: None
Accept pipeline input: True
Accept wildcard characters: False
```