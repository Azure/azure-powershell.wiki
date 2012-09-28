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