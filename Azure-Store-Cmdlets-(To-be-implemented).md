## Get all the available Azure Store Add-Ons for purchasing
```
Get-AzureStoreAvailableAddon [[-CountryCode] <String>]
```

Get all the available Azure Store Addons.
* ``-CountryCode``: only return the Azure Store Addons available in that country.

```
New-AzureStoreAddOn [-Name] <String> [-Provider] <String> [-Addon] <String> [-Plan] <String> [[-Location] <String>] [[-PromotionCode] <String>] [[-SubscriptionName] <String>]
```

```
Get-AzureStoreAddon [[-Name] <String>] [[-Provider] <String>] [[-Location] <String>] [[-SubscriptionName] <String>]
```

```
Set-AzureStoreAddon [-Name] <String> [-Plan] <String> [[-PromotionCode] <String>] [[-Provider] <String>] [[-Location] <String>] [[-SubscriptionName] <String>]
```

```
Remove-AzureStoreAddon [-Name] <String> [[-Provider] <String>] [[-Location] <String>] [[-SubscriptionName] <String>]
```
