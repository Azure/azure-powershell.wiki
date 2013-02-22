_**To be implemented**_

***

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

```
Get-AzureWebsiteLog [[-Newest] <Int32>] [[-Level] <Int32[]>] [[-Filter] <String>] [[-Name] <String>]
Get-AzureWebsiteLog [[-Paging] <Int32>] [[-Level] <Int32[]>] [[-Filter] <String>] [[-Name] <String>]
Get-AzureWebsiteLog [[-Level] <Int32[]>] [[-LogPath] <String[]>] [[-Filter] <String>] [[-Name] <String>]
 [-Tail [<SwitchParameter>]]
```

* __Parameters__
  - ``-Name``: Specify the name of the website you want to export the logs. If not provided, it will try to find the website name from cwd if it's a repo. Otherwise, it will fail.
  - ``-Newest``: Get the newest n logs. Default is 100. If there is not enough logs returned, return all of them. **Notice** that it cannot be used together with ``Paging`` or ``-Tail``.
  - ``-Level``: Specify the levels of the logs you want to get. Default is all. You can provide a single integer or an array of integers which indicates the levels.
  - ``-LogPath``: Specify the paths of the logs you want to get. Default is **Application**. You can provide a single string or an array of strings which indicates the log paths. Use **Root** if you want to cover all the paths. **Notice** that this parameter is only available for log streaming mode.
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

## Download Azure Website Log

```
Save-AzureWebsiteLog [[-Output] <String>] [[-Level] <Int32[]>] [[-LogPath] <String[]>]
 [[-Source] <String[]>] [[-Name] <String>]
```

* __New Parameters__
  - ``-Output``: Specify where you want to put the exported logs.
  - ``-Name``: Specify the name of the website you want to export the logs. If not provided, it will try to find the website name from cwd if it's a repo. Otherwise, it will fail.
  - ``-Level``: **P2** Specify the levels of the logs you want to get. Default is all. You can provide a single integer or an array of integers which indicates the levels.
  - ``-LogPath``: **P2** Specify the paths of the logs you want to get. Default is **Application**. You can provide a single string or an array of strings which indicates the log paths. Use **Root** if you want to cover all the paths.
  - ``-Source``: Specify which log source you want to include. You can provide a single string or an array of strings which indicates the log sources. Possible values for now are ``azure storage`` and ``file drive``. **Notice** that the names for the values may change.
* __Output__
* __Verbose__

## References

* [Get-EventLog](http://technet.microsoft.com/library/hh849834.aspx)
* [Get-WinEvent](http://technet.microsoft.com/library/hh849682.aspx)