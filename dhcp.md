# DHCP Setup
```
# yum install dhcp		        #CentOS
$ sudo apt install isc-dhcp-server	#Ubuntu
---
# vim /etc/sysconfig/dhcpd		 #CentOS
$ sudo vim /etc/default/isc-dhcp-server	 #Ubuntu
---
# cp /usr/share/doc/dhcp-4.2.5/dhcpd.conf.example /etc/dhcp/dhcpd.conf	
# vi /etc/dhcp/dhcpd.conf	
---
# systemctl start dhcpd
# systemctl enable dhcpd
# systemctl enable dhcpd
```
## REPEAT FOR DHCP 2