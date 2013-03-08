```
New-AzureSBNamespace [-Name*] [-Location*]
```

Creates a new namespace

**Name**: Namespace to create
**Location**: Region to create the namespace<br>

* We should validate that the name is valid according to server rules.
* We should verify the region is valid. For now we can hardcode the region list.

```
Get-AzureSBNamespace [-Name]
```

Retrieve the list of namespaces <br>

* If there is an error when specifying a name, we should make the HTTP call to get the list and check if it exists in the list.


**Name**: Specific namespace to retrieve details for <br>

```
Remove-AzureSBNamespace [-Name*]
```

Remove a namespace

**Name**: Namespace to remove <br>

* If there is an error when specifying a name, we should make the HTTP call to get the list and check if it exists in the list.

```
Get-AzureSBLocation
```

Retrieve the list of available locations

```
Test-AzureName [-Namespace] (P2)
```

Verify whether the namespace is available

**Namespace**: Namespace to verify

***

[ ]: Parameter can be passed positionally <br>
*: Required parameter <br>