All the pull requests contain [breaking changes](https://github.com/Azure/azure-powershell/blob/master/documentation/breaking-changes/breaking-changes-definition.md) is going to break the pipeline. You are required to avoid breaking changes in regular releases. If you do want to release a breaking change, please follow the steps below.

## Notify the customer of Breaking Changes
Add the [breaking change notifications](https://github.com/Azure/azure-powershell/blob/master/documentation/breaking-changes/breaking-changes-attribute-help.md) to the cmdlets that is about to breaking-changed in the master branch
Please note breaking change notification should be released 2 sprints ahead of the breaking change itself is released.

## Release the breaking changes
Breaking changes can only be release in major release, usually twice a year. Please refer to [Release Schedule](https://github.com/Azure/azure-powershell/milestones).

Please commit your breaking changes to master in the sprint of major release.
In the commit, you should
- suppress the breaking change errors in "tools/StaticAnalysis/Exceptions/${ModuleName}/BreakingChangeIssues.csv"
```
"AssemblyFileName","ClassName","Target","Severity","ProblemId","Description","Remediation"
"Microsoft.Azure.PowerShell.Cmdlets.Network.dll","Microsoft.Azure.Commands.Network.NewAzFirewallPolicyNatRuleCommand","New-AzFirewallPolicyNatRule","0","1050","The parameter set '__AllParameterSets' for cmdlet 'New-AzFirewallPolicyNatRule' has been removed.","Add parameter set '__AllParameterSets' back to cmdlet 'New-AzFirewallPolicyNatRule'."
```
- remove the unnecessary breaking change notifications
