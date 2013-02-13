_**In Progress**_

***

## Table of Content

* [Get all the available Azure Store Add-Ons for purchasing](#get-all-the-available-azure-store-add-ons-for-purchasing)
* [Get the locations where Azure Store is supported](#get-the-locations-where-azure-store-is-supported)
* [Get One or All Azure Store Add-Ons you purchased](#get-one-or-all-azure-store-add-ons-you-purchased)
* [Purchase an Azure Store Add-On](#purchase-on-azure-store-add-on)
* [Change the Plan and/or Promotion Code of an Azure Store Add-On](#change-the-plan-and-or-promotion-code-of-an-azure-store-add-on)
* [Remove an Azure Store Add-On you purchased](#remove-an-azure-store-add-on-you-purchased)

## <a name="get-all-the-available-azure-store-add-ons-for-purchasing"/> Get all the available Azure Store Add-Ons for purchasing

```bash
Get-AzureStoreAvailableAddOn [[-Country] <String>]
```

* **Parameters**
    * ``-Country``: If specified only return the Azure Store Add-Ons available in that Country. Default is ``US``.
* **Output**
    ```bash
    Provider        Addon        Plans
    --------------  -----------  ------------------------------------
    Sendgrid        SendGrid     free, bronze, silver, gold, platinum
    Bing            Search       2.5M-1, 100K-1
    MongoLab        MongoDB      Free
    ```
    **Notice** that there we will show the identifiers of the plan, add-on and plan so that people can use them directly as the parameters of other Azure Store cmdlets.
* **Verbose**

* **Errors**
   - Should check that country code is in proper form (two character ISO-3166) or return an error statign that a two character country code is required

## <a name="get-the-locations-where-azure-store-is-supported"/> Get the locations where Azure Store is supported

```bash
Get-AzureStoreLocation
```

* **Parameters**: None
* **Output**:
* **Verbose**:

## <a name="get-one-or-all-azure-store-add-ons-you-purchased"/> Get One or All Azure Store Add-Ons you purchased

```bash
Get-AzureStoreAddOn [[-Name] <String>] [[-Provider] <String>] [[-Location] <String>]
 [-ExtendedDetails [<SwitchParameter>]]
```

* **Parameters**
    * ``-Name``: Name of the add-on instances you want to get.
        * If provided, will return all the instances which match the name if provided.
        * If not provided, will return all the add-on instances of the subscription.
    * ``-Provider``: Identifier of the provider of the add-on instances you want to get.
        * If provided, will return only the add-on instances you have of the provider.
        * If not provided, will return the add-on instances you have of any provider.
    * ``-Location``: Name of the location of the add-on instances you want to get.
        * If provided, will return only the add-on instances you have in that location.
        * If not provided, will return the add-on instances you have in all locations.
    * ``-ExtendedDetails``: If specified, returns output items and usage meters information in addition to the core settings.
* **Output**: One add-on object or a list of add-on objects. Each object is shown as the following format.
  * Without ``-ExtendedDetails``:
    ```bash
    Name                : Bing-Search123
    Provider            : DataMarket
    AddOn               : Bing-Search
    Plan                : 5K-1
    Location            : West US
    SchemaVersion       : 1.0
    State               : Started
    LastOperationStatus :
                          Type   : Create
                          Result : Succeeded
    ```
  * With ``-ExtendedDetails``:
    ```bash
    Name                : Bing-Search123
    Provider            : DataMarket
    AddOn               : Bing-Search
    Plan                : 5K-1
    Location            : West US
    SchemaVersion       : 1.0
    State               : Started
    LastOperationStatus :
                          Type   : Create
                          Result : Succeeded
    OutputItems         :
                          PrimaryAccountKey   : none
                          TransactionBalance  : 0
                          OAuthToken          : none
                          DataMarketAccountId : none
    UsageMeters         :
                          Name     : PrimaryAccountKey
                          Unit     : generic
                          Included : 1000000000
                          Used     : DaSKiwpMQ+U9Kj5j/PFlQr309cuQgb4LPpso2a4rTU=

                          Name     : TransactionBalance
                          Unit     : generic
                          Included : 1000000000
                          Used     : 5000

                          Name     : OAuthToken
                          Unit     : generic
                          Included : 1000000000
                          Used     : Audience=https%3a%2f%2fapi.datamarket.azure.com%2f&ExpiresOn=1360284301&Issuer=h...

                          Name     : DataMarketAccountId
                          Unit     : generic
                          Included : 1000000000
                          Used     : 9727f4cb-65ad-4f30-bb2e-8280bdeea9f6
    ```
* **Verbose**

## <a name="purchase-an-azure-store-add-on"/> Purchase an Azure Store Add-On

```bash
New-AzureStoreAddOn [-Name] <String> [-Provider] <String> [-Addon] <String> [-Plan] <String>
 [[-Location] <String>] [[-PromotionCode] <String>]
```

* **Parameters**
    * ``-Name``: Name of the add-on instance being created. Must be unique per provider per location.
    * ``-Provider``: Identifier of the provider of the add-on.
    * ``-Addon``: Identifier of the add-on you want to purchase.
    * ``-Plan``: Identifier of the plan you want to purchase.
    * ``-Location``: Location of the add-on instance being created. Default is ``East US``.
    * ``-PromotionCode``: Promotion Code if you have any.
    * ``-WhatIf``:
* **Prompt**
    * Microsoft Add-Ons
        ```bash
By typing "Yes", I (a) authorize Microsoft to charge my current payment method on a monthly basis 
for the amount indicated at <url> for <plan> until my service is cancelled or terminated, and (b) 
agree to the <provider>’s terms of user and privacy statement at <url> and (c) agree to sharing my 
contact information with <provider>.
        ```
    * Non-Microsoft Add-Ons
        ```bash
By typing "Yes", I (a) authorize Microsoft to charge my current payment method on a monthly basis 
for the amount indicated at <url> for <plan> until my service is cancelled or terminated, and (b) 
acknowledge the offering is provided by <provider>, not Microsoft, and agree to <provider>’s terms of 
use and privacy statement at <url> and (c) agree to sharing my contact information with <provider>.
        ```
* **Output**: The same as ``Get-AzureStoreAddon`` with a single add-on instance returned.
* **Verbose**:

## <a name="change-the-plan-and-or-promotion-code-of-an-azure-store-add-on"/> Change the Plan and/or Promotion Code of an Azure Store Add-On

```bash
Set-AzureStoreAddOn [-Name] <String> [-Plan] <String> [[-PromotionCode] <String>]
 [[-Provider] <String>] [[-Location] <String>]
```

* **Parameters**
    * ``-Name``: Name of the add-on instance you want to change. If there are more than 1 add-on instance with the given name, operation will abort and an error will be reported.
    * ``-Plan``: Name of the new plan you are going to use. It cannot be the same as the current plan.
    * ``-PromotionCode``: Promotion code you can apply to the new plan if you have any. It only works when you specify the ``-Plan`` parameter and set it to a new plan.
    * ``-Provider``: Name of the provide of the add-on instance you want to change. Use this parameter will narrow down add-on instances.
    * ``-Location``: Location of the add-on instance you want to change. Use this parameter will narrow down add-on instances.
* **Prompt**
    * Microsoft Add-Ons
        ```bash
Note - You will be charged the amount for the new plan, without being refunded for time remaining 
in the existing plan.
By typing "Yes", I (a) authorize Microsoft to charge my current payment method on a monthly basis 
for the amount indicated at <url> for <plan> until my service is cancelled or terminated, and (b) 
agree to the <provider>’s terms of user and privacy statement at <url> and (c) agree to sharing my 
contact information with <provider>.
        ```
    * Non-Microsoft Add-Ons
        ```bash
Note - You will be charged the amount for the new plan, without being refunded for time remaining 
in the existing plan.
By typing "Yes", I (a) authorize Microsoft to charge my current payment method on a monthly basis 
for the amount indicated at <url> for <plan> until my service is cancelled or terminated, and (b) 
acknowledge the offering is provided by <provider>, not Microsoft, and agree to <provider>’s terms of 
use and privacy statement at <url> and (c) agree to sharing my contact information with <provider>.
        ```
* **Output**: The same as ``Get-AzureStoreAddon`` with a single add-on instance returned.
* **Verbose**:

## <a name="remove-an-azure-store-add-on-you-purchased"/> Remove an Azure Store Add-On you purchased

```bash
Remove-AzureStoreAddOn [-Name] <String> [[-Provider] <String>] [[-Location] <String>]
```

* **Parameters**
    * ``-Name``: Name of the add-on instance you want to remove. If there are more than 1 add-on instance with the given name, operation will abort and an error will be reported.
    * ``-Provider``: Name of the provide of the add-on instance you want to remove. Use this parameter will narrow down add-on instances.
    * ``-Location``: Location of the add-on instance you want to remove. Use this parameter will narrow down add-on instances.
    * ``-WhatIf``:
* **Prompt**
    ```bash
If you delete this addon, your data may be deleted and the operation may not be undone. 
You may have to purchase it again from the Azure Store to use it. The price of the add-on 
may not be refunded. Are you sure you want to delete this add-on? Enter “Yes” to confirm.
    ```
* **Output**: See what the REST API returns.
* **Verbose**: