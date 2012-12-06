## Management.CloudService
The error channel has default behavior with all cmdlets that it emits the propagated exceptions as they are except for `CommunicationException` as it tries to give more HTTP friendly error for this particular exception.
### Add-AzureCacheWorkerRole
**Output Channel**

Object Type
```c#
Microsoft.WindowsAzure.Management.CloudService.ServiceDefinitionSchema.WorkerRole
```
Properties
```c#
RoleName - string
```
### New-AzureServiceProject
**Output Channel**

Object Type
```c#
Microsoft.WindowsAzure.Management.CloudService.Model.AzureService
```
Properties
```c#
ServiceName - string
RootPath - string
```
**Verbose Channel**
Creation successful
>
Service has been created at _root path_
>
### Disable-AzureRemoteDesktop
No messaging provided
### Enable-AzureMemcacheRole
**Error Channel**

**Verbose Channel**
