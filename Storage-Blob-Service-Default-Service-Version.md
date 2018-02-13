# Feature Name - Storage Blob Service Default Service Version
- Please ensure that design complies with [PowerShell Design Guidelines](https://github.com/Azure/azure-powershell/wiki/PowerShell-Cmdlet-Design-Guidelines)

## Planned PowerShell Release Milestone 
- Dec. 2017

## Service Release Details 
- The service already released

## Contact Information
 - Main developer contacts weiwei@microsoft.com; weiwei] 
 - PM contact [seguler@microsoft.com;]
 - Other people who should attend a design review [email] - None

## High Level Scenarios
- DefaultServiceVersion indicates the default version to use for requests to the Blob service if an incoming request’s version is not specified. Possible values include version 2008-10-27 and all more recent versions. 
- Applies only to the Blob service. See more details in https://docs.microsoft.com/en-us/rest/api/storageservices/set-blob-service-properties

 * Sample of end-to-end usage

`PS C:\windows\system32> Update-AzureStorageServiceProperty -ServiceType Blob -DefaultServiceVersion 2017-04-17`

`PS C:\windows\system32> Get-AzureStorageServiceProperty -ServiceType Blob`

`Logging.Version                     : 1.0`

`Logging.LoggingOperations           : None`

`Logging.RetentionDays               : `

`HourMetrics.Version                 : 1.0`

`HourMetrics.MetricsLevel            : ServiceAndApi`

`HourMetrics.RetentionDays           : 7`

`MinuteMetrics.Version               : 1.0`

`MinuteMetrics.MetricsLevel          : None`

`MinuteMetrics.RetentionDays         : `

`Cors                                : `

`DefaultServiceVersion               : 2017-07-29`


## Syntax changes

### New Cmdlet

```powershell


Get-AzureStorageServiceProperty [-ServiceType] <StorageServiceType> [-Context <IStorageContext>]
 [<CommonParameters>]

Update-AzureStorageServiceProperty [-ServiceType] <StorageServiceType> [-DefaultServiceVersion <String>]
 [-PassThru] [-Context <IStorageContext>] [-WhatIf] [-Confirm] [<CommonParameters>]
```


### Changed cmdlet
None