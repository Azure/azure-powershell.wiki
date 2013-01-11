## Get all the available Azure Store Add-Ons for purchasing
```
Get-AzureStoreAvailableAddon [[-Market] <String>]
```
* **Parameters**
    * ``-Market``: if specified only return the Azure Store Add-Ons available in that market. Otherwise, return the Azure Store Add-Ons available in all markets.
* **Output**

## Purchase an Azure Store Add-On
```
New-AzureStoreAddOn [-Name] <String> [-Provider] <String> [-Addon] <String> [-Plan] <String>
 [[-Location] <String>] [[-PromotionCode] <String>] [[-SubscriptionName] <String>]
```
* **Parameters**
* **Output**

## Get One or All Azure Store Add-Ons you purchased
```
Get-AzureStoreAddon [[-Name] <String>] [[-Provider] <String>] [[-Location] <String>]
 [[-SubscriptionName] <String>]
```

## Change the Plan and/or Promotion Code of an Azure Store Add-On
```
Set-AzureStoreAddon [-Name] <String> [-Plan] <String> [[-PromotionCode] <String>]
 [[-Provider] <String>] [[-Location] <String>] [[-SubscriptionName] <String>]
```
* **Parameters**
* **Output**

## Remove an Azure Store Add-On you purchased
* **Parameters**
* **Output**

```
Remove-AzureStoreAddon [-Name] <String> [[-Provider] <String>] [[-Location] <String>]
 [[-SubscriptionName] <String>]
```