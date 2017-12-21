Feature Name: 
Ip Tags for Public IP Address 

Planned PowerShell Release Milestone:
The earliest the better. (2018-01-26 is the latest in the link)

Service Release Details:
General Release

What is the expected service release date?:
Already released.

Contact Information:
Dev: chsrini@microsoft.com (GitHub:chandrasekarsrinivasan)
PM contact: anavin@microsoft.com
Other people who should attend a design review: murocha@microsoft.com, avgupt@microsoft.com

High Level Scenarios:
IpTag is way to restrict the range of IPaddresses allocated. IpTag 
requires two fields IpTagType and Tag. IpTagType can be two types FirstPartyUsage
and NetworkDomain. Tag has no restrictions and can have examples like “/Sql”.
New-AzureRmPublicIpTag is used in publicIpAddress creation 
with these specific tags for allocation.

Syntax changes:
New Cmdlet:
New-AzureRmPublicIpTag
Usage:
PS C:\> New-AzureRmPublicIpTag   -IpTagType <String> -Tag <String> 

     IpTagType    |    Tag     |
------------------|------------|
 FirstPartyUsage  |  \Sql      |


Changed cmdlet
New-AzureRmPublicIpAddress
Add a new parameter IpTag as input
