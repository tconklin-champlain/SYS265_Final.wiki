# [AD GPO](https://docs.google.com/document/d/1usqLWl_T2wW8VGyDLfMXOUx4aYT1DeBVm0uT2bbR5N0/edit# "AD GPO")
## Digital File Storage setup
### OU GUI
Creation
1. Server Manager -> Local Server
1. Active Directory Users & Computers
1. Select Domain -> New OU

Deletion
1. Go into properties change accidental deletion
1. Delete the OU
![Dfs](https://cdn.discordapp.com/attachments/578082700825591811/921259597229084692/unknown.png)## 
### OU Powershell
```
# OU Creation
New-ADOrganizationalUnit "NAME OF OU"

# OU Deletion
$ou = "TARGET" 
Set-ADOrganizationalUnit -Identity $ou -ProtectedFromAccidentalDeletion $false Remove-ADOrganizationalUnit -Identity $ou -Confirm:$false -Verbose

# Moving Items
MoveADObject -Identity "OBJECT TO MOVE" -TargetPath "PATH TO TARGET" -Verbose (For good measure)

# Searching Event Log
Get-EventLog -ComputerName "INSERT NAME HERE"
```