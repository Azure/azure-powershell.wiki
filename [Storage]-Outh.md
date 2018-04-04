# Feature Name

OAuth

## Planned PowerShell Release Milestone
> See [Release milestones](https://github.com/azure/azure-powershell/milestones)

2018-05-01 (//Build) 

## Service Release Details
> - Is this an Embargoed Preview, A Public Preview, or a General Release?

Public Preview
> - What is the expected service release date?

Feature Team plan to public preview on Build
## Contact Information
> - Main developer contacts [emails + github aliases]
* Yang Xia <yaxia@microsoft.com>;Jason Yang (AZURE STORAGE) <yabo@microsoft.com>
> - PM contact [email + github alias] 
* Chris Brooks <cbrooks@microsoft.com>
> - Other people who should attend a design review [email]

## High Level Scenarios
> Describe how your feature is intended to be used by customers.
* This feature can use the AAD authentication to access data plan object Blob and Queue.
* User will request an access token with audience https://storage.azure.com, and then use the token to access the specific Storage Account.
* You can see more detail of the feature in https://microsoft.sharepoint.com/:w:/t/XStore/Ecm4aXUVnABLjhxOjPbvouUBv48tyB_rf-zUvfpgyGtOwg?e=419bb9007dcb43d4811bcd3f9b565210
> * Piping scenarios / how these cmdlets are used with existing cmdlets  
* Will add a new Authentication -OAuth to existing cmdlet "New-AzureStorageContext", and will create OAuth Storage Context with the cmdlets, and use it in Following data plane cmdlets (like create container, upload blob ...)

> * Sample of end-to-end usage
1.	Login (I tested with user credential or service principle, both works)

`Login-AzureRMAccount `

2.	Create a PowerShell Storage Context with Oauth (don’t need login again)

`$ctx = New-AzureStorageContext -StorageAccountName $storageAccountName -OAuth`

3.	Use the storage context to run dataplane stroage cmdlets, like create a container

`New-AzureStorageContainer -Name test -Context $ctx  `

## Syntax changes
> This should include PowerShell-help style syntax descriptions of all new and changed cmdlets, similar to the syntax portion of PowerShell help (or markdown help), for example:
> ### New Cmdlet
N/A

> ### Changed cmdlet

Add 2 parameter Sets to New-AzureStorageContext cmdlets. You can find code change for this feature including help change in the [commit link](https://github.com/wastoresh/azure-powershell/commit/1fb24d41459f3fba2b4626abad6742f2c28eb2a4)
### OAuthAccount
```
New-AzureStorageContext [-StorageAccountName] <String> [-OAuth] [-Protocol <String>] [-Endpoint <String>]
 [<CommonParameters>]
```

### OAuthAccountEnvironment
```
New-AzureStorageContext [-StorageAccountName] <String> [-OAuth] [-Protocol <String>] -Environment <String>
 [<CommonParameters>]
```

> _Note:_ please make sure to check out our [`Piping in PowerShell`](https://github.com/Azure/azure-powershell/wiki/Piping-in-PowerShell) document to ensure you have the piping scenarios covered in your cmdlets.