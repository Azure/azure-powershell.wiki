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
### Disable-AzureRemoteDesktop
No messaging provided
### Enable-AzureMemcacheRole
**Error Channel**

Cache worker role does not exist
Web role to enable caching on does not exist

>The provided role name _cache role name/web role name_ does not exist.

The role to enable cache on is not web role

>Enable-AzureMemcacheRole is supported for web roles only. Verify that " _role name_ " is a web role.

Cache is already enabled for the web role

>Memcache is already enabled for web role " _web role name_ ".

**Verbose Channel**

Memcache is enabled successfully on the web role

>Memcache is enabled for role " _web role name_ " using cache role " _cache worker role name_ " to connect use server name " _host name_ " with port _shim port_
### Enable-AzureServiceProjectRemoteDesktop
**Error Channel**

Password is not provided

>Argument required "Password"

The provided password is not complex

>The password should include at least three different kinds of characters (uppercase, lowercase, digits, and other symbols) and be at least six characters long.

### Get-AzureServiceProjectRoleRuntime
**Output Channel**

Object Type
```c#
List<Microsoft.WindowsAzure.Management.CloudService.Model.CloudRuntimePackage>
```
Properties
```c#
Runtime - Microsoft.WindowsAzure.Management.CloudService.Model.Runtime
Version - string
PackageUri - System.Uri
IsDefault - bool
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

>Service has been created at _root path_

### Set-AzureServiceProject
**Output Channel**

Object Type
```c#
Microsoft.WindowsAzure.Management.CloudService.Model.ServiceSettings
```
Properties
```c#
Slot - string
Location - string
Subscription - string
StorageAccountName - string
```

### Set-AzureServiceProjectRole
No messaging provided
### 