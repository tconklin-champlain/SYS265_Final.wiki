# Ansible Controller Build

## Internet Connectivity

1. Edit Netplan file located @ /etc/netplan/00-installer-config.yaml to look like the following file:
![](https://i.imgur.com/xihey27.png)

2. sudo netplan apply

3. Add IP to DNS server on management system

## Ansible

### Pre requisites

have ssh and pssh installed
internet connectivity

1. Install Ansible 
sudo apt install ansible

Answer Yes to any questions

2. Create a host file in the same folder as ansible (most likely /etc/ansible), ansible hostfile consists of resolvable hostnames

3. run the command 'ansible -i -b <location of hostfile> -a "lorem ipsum"'


