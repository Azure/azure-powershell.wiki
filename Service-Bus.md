## Design for Service Bus Powershell

     New-AzureSBNamespace -Name -Location
Creates a new namespace

     Get-AzureSBNamespace [-Name]
Retrieve the list of namespaces <br>

**Name**: Specific namespace to retrieve details for <br>

     Remove-AzureSBNamespace -Name
Remove a namespace

**Name**: Namespace to remove <br>

     Get-AzureServiceSBLocation
Retrieve the list of available locations

     Test-AzureName -Namespace (P2)
Verify whether the namespace is available

**Namespace**: Namespace to verify

