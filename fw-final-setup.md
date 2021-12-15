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
---
## **Step BY Step**
```
1. Select 2 to Set interface IP Address
1. Select 1 again to pick the WAN interface
1. Do not use DHCP for the WAN IPv4 address
1. You are using a 24 bit subnet mask
1. For the WAN, your upstream gateway is 10.0.17.2
1. Use the gateway as your IPv4 name server as well
1. We will not be using IPv6, respond no when asked about DHCP.
1. Press <ENTER> to bypass IPv6 configuration
1. When asked about HTTP for the GUI, respond no (we want to use secure https)
---
1. Select 2 again to configure the other Interface's IP Address
1. Select 2 to pick the LAN interface
1. We are not using DHCP
1. Your LAN IP Address is 10.0.5.2.  This is the same for every student.
1. You are using a 24 bit subnet mask
1. You do not have an upstream LAN gateway (you are the gateway for the LAN).  Press <ENTER>
1. No DHCP
1. Press <ENTER> to bypass IPv6 configuration
1. Do not enable a LAN DHCP Server
1. Do not revert to HTTP
```
1. Navigate to firewall ip to finish setup
* Navigate to 172.16.1.2 and complete the wizard
> 💡 Be sure to uncheck "Block private networks from entering via WAN"