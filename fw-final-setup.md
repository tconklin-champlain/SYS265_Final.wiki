#Firewall Setup
# 📕SYS-255
##  [Pfsense Virtual Firewall & Windows 10 Configuration](https://docs.google.com/document/d/1-XcJ2gEjgBkTEluPB4NYKCjHchag2m1UZANIAqLSLMU/edit "Lab 1")
### Quick Setup:
| Pfsense | Default Credentials
|----------|---------|
| Username: | *admin* |
| Password: | *pfsense* |
1. Assign interfaces
* em0 to WAN
* em1 to LAN
1. Setup interface IP address
* WAN = 10.0.17.106
* LAN = 172.16.1.2
> **Step BY Step**
Select 2 to Set interface IP Address
Select 1 again to pick the WAN interface
Do not use DHCP for the WAN IPv4 address
You are using a 24 bit subnet mask
For the WAN, your upstream gateway is 10.0.17.2
Use the gateway as your IPv4 name server as well
We will not be using IPv6, respond no when asked about DHCP.
Press <ENTER> to bypass IPv6 configuration
When asked about HTTP for the GUI, respond no (we want to use secure https)
Select 2 again to configure the other Interface's IP Address
Select 2 to pick the LAN interface
We are not using DHCP
Your LAN IP Address is 10.0.5.2.  This is the same for every student.
You are using a 24 bit subnet mask
You do not have an upstream LAN gateway (you are the gateway for the LAN).  Press <ENTER>
No DHCP
Press <ENTER> to bypass IPv6 configuration
Do not enable a LAN DHCP Server
Do not revert to HTTP

1. Navigate to firewall ip to finish setup
* Navigate to 172.16.1.2 and complete the wizard
> 💡 Be sure to uncheck "Block private networks from entering via WAN"