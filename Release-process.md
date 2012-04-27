# Release Process

## 1 week before release, notify partner teams / marketing of pending changes
email azurenodesdkann

## Updating binaries
1. Open the **AzureDeploymentCmdlets** solution and edit the AssemblyInfo.cs file and increment `[assembly: AssemblyFileVersion("1.0.3.0")]`.
2. Build the project

## Updating setup
1. Open the **azuresdk-nodejs** solution and edit the azurecmd.wxs file
2. Increment the assembly version
``` xml
<?define version="0.5.3" ?>
```
3. Don't touch these until it is a major spring/fall release
``` xml
<?define productName="Windows Azure PowerShell for Node.js - November 2012" ?>
<?define versionedFolder="Nov2011" ?>
<?define versionedStartMenuFolder="Windows Azure SDK for Node.js - November 2011" ?>
```

## Updating scaffolding
1. If the scaffolding needs updating, drop the right files into these locations
```
\src\AzureDeploymentCmdlets\Resources\Scaffolding\Node\WebRole\bin
\src\AzureDeploymentCmdlets\Resources\Scaffolding\Node\WorkerRole
```

## Producing a signed installer
1. At this point you're ready to produce a signed installer. Commit and push your changes to the dev branch.
2. Go to http://asdk1/sign and force the task "Build and sign Azure Tools for node.js"

## Updating WebPI feed
1. Open the file setup\toolsproductlist_webpi_nodejs_entries.xml
2. Do update `<title resourceName>` with the correct month, even if it's not a major release
3. For every element that you're updating, refresh the `<updated>` tag
4. For the AzureNodePowerShell entry, update `<minimumVersion>` to match what you put in step #1 of "Updating binaries", in two places
5. For the NodeJS entry update the `<version>`, `<minimumVersion>` (in two places), and `<link>` to the same version you checked into scaffolding in the "Updating scaffolding" step
6. Check it in

## Testing WebPI feed
1. Upload the candidate installer to http://sharepoint/sites/node/Shared%20Documents/
2. Make a local copy of toolsproductlist_webpi_nodejs_entries.xml and replace the fwlink to the deployment tools with the link to the candidate installer above. If needed replace the fwlink to the Node installer with a direct link to the installer on http://nodejs.org.
3. Edit http://sharepoint/sites/node/Shared%20Documents/toolsproductlist.xml and merge in the entries from your modified toolsproductlist_webpi_nodejs_entries.xml.
4. Run http://sharepoint/sites/node/Shared%20Documents/webpi.reg on a machine with WebPI installed
5. When you run WebPI, you should now see your new release

## Let partner teams / marketing know when it goes live
email azurenodesdkann

## Final steps
1. When we are ready to release, update the final deployment tools .msi to https://github.com/WindowsAzure/azure-sdk-tools/downloads
2. Push from the dev to the master branch of azure-sdk-tools
3. Update GO links using LinkTrax tool (look for it on MSW)
  * 9790230 - should point to the latest deployment tools .msi on https://github.com/WindowsAzure/azure-sdk-tools/downloads
  * 9791865 - should point to the correct node .msi on http://nodejs.org
  * 9790232 - should point to the latest iisnode .msi on https://github.com/WindowsAzure/iisnode/downloads
4. Send the updated WebPI feed (the one from step #6 of "Updating WebPI" feed, not the hacked one from the "Testing WebPI feed" step) to csfanos to publish.