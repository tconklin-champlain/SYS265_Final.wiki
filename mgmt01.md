# Setting up Windows Server GUI to manage AD
### Joining to a new domain through GUI
1. Control Panel -> System & Security
1. System -> System Properties
1. Change Domain
### Joining to a new domain through Powershell:
1. Run <code>powershell</code>
1. Enter <code>add-computer –domainname yourname.local -restart</code>
> ✨ **After mgmt01 is connected to the domain all you need to do is add the DNS servers to the list and you are all set.**
---
![Add Server](https://cdn.discordapp.com/attachments/578082700825591811/920820464601931776/unknown.png)
![Add Server](https://cdn.discordapp.com/attachments/578082700825591811/920820736329936946/unknown.png)