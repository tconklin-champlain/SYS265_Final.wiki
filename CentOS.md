# CentOS Internet Connectivity

1. use nmtui for static IP, subet, DNS, default gateway, and domain. 

2. use systemctl to restart the network

3. use firewall-cmd to allow ports 53, 80, and 443 on both UDP and TCP

firewall-cmd --permanent --zone=public --add-port=80/tcp 

4. firewall-cmd --reload

5. Check to see that the firewall is running and active 

systemctl status firewalld


