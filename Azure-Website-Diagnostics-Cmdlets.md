_**To be implemented**_

***

These cmdlets are designed in a similar pattern of ``Get-WinEvent``.

## Configure Azure Website Diagnostics Settings

```
Set-AzureWebsite
```
* __New Parameters (Naming TDB, waiting for Azure Portal design)__
  - Enabling Diagnostics for Azure Drive
  - Verbosity level for Azure Drive Diagnostics
  - Enabling Diagnostics to Table Storage
  - Verbosity level of Table diagnostics
  - Set Table storage to be used for the Diagnostic data
* __Output__
* __Verbose__

## View Azure Website Log

### Modeled After ``Get-WinEvent``
```
Get-AzureWebsiteLog [[-Max] <Int64>] [[-FilterHashtable] <Hashtable[]>] [[-Name] <String>]
 [-Oldest [<SwitchParameter>]]
Get-AzureWebsiteLog [[-FilterHashtable] <Hashtable[]>] [[-Name] <String>] [-Tail [<SwitchParameter>]]
Get-AzureWebsiteLog -ListPath [<SwitchParameter>]
```
[[-Level] <Int32[]>] [[-Path] <String[]>]
* __Parameters__
  - ``-Name``: Specify the name of the website you want to export the logs. If not provided, it will try to find the website name from cwd if it's a repo. Otherwise, it will fail.
  - ``-Max``: Specifies the maximum number of logs that this cmdlet returns. Enter an integer. The default is to return all the events in the logs or files. **Notice** that it cannot be used together with ``-Tail``.
  - ``-FilterHashtable``: Uses a query in hash table format to select logs from one or more logs. The query contains a hash table with one or more key-value pairs. Hash table queries have the following rules:
    - Keys and values are case-insensitive.
    - Each key can be listed only once in each hash-table.
    - The valid key-value pairs are as follows:
      - ``Level <Int32[]>``: 
      - ``Path <String[]>``: 
      - ``StartTime <DateTime>``: 
      - ``EndTime <DateTime>``:


- ``-Level``: Specify the levels of the logs you want to get. Default is all. You can provide a single integer or an array of integers which indicates the levels.
  - ``-Path``: Specify the paths of the logs you want to get. Default is **Application**. You can provide a single string or an array of strings which indicates the log paths. Use **Root** if you want to cover all the paths. **Notice** that this parameter is only available for log streaming mode.
  
- ``-Filter``: Specify a string which will be used to match the log content. Only the logs which include this string will be returned.
  - ``-Paging``: Get the logs with the given page size. Behavior is similar as ``Out-Host -Paging`` but without the "next line" option (due to performance reason). **Notice** that it cannot be used together with ``-Newest`` or ``-Tail``.
  - ``-Tail``: Set this cmdlet to log streaming mode. **Notice** that it cannot be used together with ``-Newest`` or ``-Paging``.
* __Output__
```
2013-01-25T21:54:43  PID[8512] Error       sample error
2013-01-25T21:54:44  PID[8512] Warning     sample warning
2013-01-25T21:54:44  PID[8512] Information sample information
2013-01-25T21:54:44  PID[8512] Verbose     sample message
```
* __Verbose__

### Modeled After OData

Get-AzureWebsiteLog [[-Top] <Int32>] [[-Skip] <Int32>] [[-Filter] <ODataFilterObject>] [[-Name] <String>]
Get-AzureWebsiteLog [[-Filter] <ODataFilterObject>] [[-Name] <String>] [-Tail [<SwitchParameter>]]
Get-AzureWebsiteLog -ListPath [<SwitchParameter>]

## Download Azure Website Log

```
Save-AzureWebsiteLog [[-Output] <String>] [[-Source] <String[]>] [[-Level] <Int32[]>]
 [[-LogPath] <String[]>] [[-Name] <String>]
```

* __New Parameters__
  - ``-Output``: Specify where you want to put the exported logs.
  - ``-Source``: Specify which log source you want to include. You can provide a single string or an array of strings which indicates the log sources. Possible values for now are ``azure storage`` and ``file drive``. **Notice** that the names for the values may change.
  - ``-Level``: **P2** Specify the levels of the logs you want to get. Default is all. You can provide a single integer or an array of integers which indicates the levels.
  - ``-LogPath``: **P2** Specify the paths of the logs you want to get. Default is **Application**. You can provide a single string or an array of strings which indicates the log paths. Use **Root** if you want to cover all the paths.
  - ``-Name``: Specify the name of the website you want to export the logs. If not provided, it will try to find the website name from cwd if it's a repo. Otherwise, it will fail.
* __Output__
* __Verbose__

## References

* [Get-WinEvent](http://technet.microsoft.com/library/hh849682.aspx)
* [Get-EventLog](http://technet.microsoft.com/library/hh849834.aspx)
* [Processing Event Logs in PowerShell - Part I](http://blogs.msdn.com/b/powershell/archive/2009/05/21/processing-event-logs-in-powershell.aspx)
* [Processing Event Logs in PowerShell - Part II](http://blogs.msdn.com/b/powershell/archive/2009/06/11/windows-event-log-in-powershell-part-ii.aspx)