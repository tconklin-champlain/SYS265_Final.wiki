# Setting up Windows Server GUI to manage AD
### Joining to a new domain through GUI
1. Control Panel -> System & Security
1. System -> System Properties
1. Change Domain
> 💡 *Best to create two accounts, one with admin privileges and one without.*
**OR**
### Joining to a new Domain through Powershell:
1. Run <code>powershell</code>
1. Enter <code>add-computer –domainname yourname.local -restart</code>