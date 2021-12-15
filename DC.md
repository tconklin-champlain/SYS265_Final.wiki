# Redundant Domain Controller Setup
## Installing Active Directory without a GUI and making a new domain on Server Core:
1. Invoke <code>powershell</code>
1. Install AD <code>Install-WindowsFeature AD-Domain-Services -IncludeManagementTools</code>
1. Create a new Forest <code>Intall-ADDSForest -DomainName yourname.local</code>
> 💡 For DC2 Do repeat the same steps minus creating a new forest since the domain has already been made!
### Domain Users
* Using Active Directory Users and Computers, create the following named users
1. first.lastname (normal user)
1. first.lastname-adm (named domain admin)
1. Add your -adm account to the Domain Admins group
![Domain Admins](https://cdn.discordapp.com/attachments/578082700825591811/920816783991144488/1.PNG)
![Domain Admins](https://cdn.discordapp.com/attachments/578082700825591811/920816989298126898/unknown.png)
# Install the DNS Server Feature
### Setting up DNS feature in ADDS:
1. Select Active Directory Domain Services
1. Add Features 
1. Pick Active Directory Domain 
1. Continue through deployment
1. Sign in as Domain Admin
![DNS](https://cdn.discordapp.com/attachments/578082700825591811/920817701352521788/unknown.png)
> 💡 Now Just do the same for DC2 and add any DNS records and they will be added to both automatically! 
### Adding a DNS record:
1. Open DNS Manager
1. Expand Foward Lookup Zones
1. Add a New Host on your domain<br> **OR**
1. Expand Reverse Lookup Zones
1. Add a New Zone