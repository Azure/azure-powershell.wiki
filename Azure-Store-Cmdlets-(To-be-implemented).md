## Get all the available Azure Store Add-Ons for purchasing
```
Get-AzureStoreAvailableAddon [[-CountryCode] <String>]
```

Get all the available Azure Store Addons.
* ``-CountryCode``: only return the Azure Store Addons available in that country.

## Purchase an Azure Store Add-On
```
New-AzureStoreAddOn [-Name] <String> [-Provider] <String> [-Addon] <String> [-Plan] <String>
 [[-Location] <String>] [[-PromotionCode] <String>] [[-SubscriptionName] <String>]
```

Get One or All Azure Store Add-Ons you purchased
```
Get-AzureStoreAddon [[-Name] <String>] [[-Provider] <String>] [[-Location] <String>]
 [[-SubscriptionName] <String>]
```

Change the Plan and/or Promotion Code of an Azure Store Add-On
```
Set-AzureStoreAddon [-Name] <String> [-Plan] <String> [[-PromotionCode] <String>]
 [[-Provider] <String>] [[-Location] <String>] [[-SubscriptionName] <String>]
```

Remove an Azure Store Add-On you purchased
```
Remove-AzureStoreAddon [-Name] <String> [[-Provider] <String>] [[-Location] <String>]
 [[-SubscriptionName] <String>]
```
