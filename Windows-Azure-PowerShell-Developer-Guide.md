##Get it!
A normal git geek can [clone](http://gitref.org/creating/) the repo.

## Configuring Visual Studio
### Enable running Windows PowerShell when debugging
- Choose any project and set it as startup project.
- Open this project properties.
- Go to Debug tab.
- Under **Start Action** pick _Start external program_ and type Windows PowerShell directory (i.e. `C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe`)

### Importing modules automatically when start debugging
- Assuming the Debug page is opened, go to **Start Options**
- In _Command line arguments_ type this command
```
-NoExit -Command "Import-Module <Modules to import>"
```
- For example this command loads two basic modules:
```
-NoExit -Command "Import-Module .\Microsoft.WindowsAzure.Management.CloudService.dll, .\Microsoft.WindowsAzure.Management.dll"
```

## Developing cmdlets
### Understanding piping

In Powershell cmdlets pipe objects between one another. Cmdlets should not return text, they should return objects.

For example, if you use our Azure cmdlets, you can do the following
```
Get-AzureWebsite | Remove-AzureWebsite
```
Get-AzureWebsite will return a set of Website objects and then invoke Remove-AzureWebsite passing each object one by one. 

#### Piping in

As long as the property names match in the objects getting returned from Get-AzureWebsite, with those of Remove-AzureWebsite, and Remove-AzureWebsite's properties are properly annotated with [Parameter(ValueFromPipeline)], then piping between them works.

In this case, the ```RemoveAzureWebsite``` and ```GetAzureWebsite``` classes both inherit from ```WebsitesBaseCmdlet```. This base class includes a "Name" parameter which is properly annotated as is shown below:

```csharp
[Parameter(Position = 0, Mandatory = false, ValueFromPipelineByPropertyName = true, HelpMessage = "The web site name.")]
[ValidateNotNullOrEmpty]
public string Name
{
   get;
   set;
}
```

ValueFromPipelineByPropertyName=true instructs Powershell to try to match any objects coming in from the pipeline by the property name and type. If it finds a match then the value will be plugged in. Multiple properties can be annotated in this way.

#### Piping out

To pipe out, you use the cmdlet's WriteObject method. This will then write the objects out to the pipeline. Below is an example of how this is done in the ```GetAzureWebsite``` class.

```
protected virtual void WriteWebsites(IEnumerable<Site> websites)
{
    WriteObject(websites, true);
}
```

For more information on piping, see the following links:

* About about piping and the pipeline : http://technet.microsoft.com/en-us/library/ee176927.aspx
* Piping in cmdlets: http://msdn.microsoft.com/en-us/library/cc303698.aspx 

We'd also recommend looking at our existing cmdlets such as the ones mentioned above.

* [GetAzureWebsite.cs](https://github.com/WindowsAzure/azure-sdk-tools/blob/master/WindowsAzurePowershell/src/Management.WebSites/Cmdlets/GetAzureWebSite.cs)
* [RemoveAzureWebsite.cs](https://github.com/WindowsAzure/azure-sdk-tools/blob/master/WindowsAzurePowershell/src/Management.WebSites/Cmdlets/RemoveAzureWebSite.cs)