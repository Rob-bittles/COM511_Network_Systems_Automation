[Personal Learning Record](../../personal_journal/personal_journal.md) | [Session Notes](../sessions/README.md) 

session 3 - vagrant configuration

We looked at confugring a DHCP session this session, this is a task that can be done with Ansible

dnsmasq is a lightweight, easily configurable DNS forwarder, caching DNS server, and DHCP/TFTP - it is designed for LANs

we install ansible_controler to act as the DHCP server for the other VMs on the dhcp_network

learning about how dnsmasq and DHCP works
showing us the commands to spin it up on the VMs as well as altering the DHCP and DNS commands, and allowing the alternation of the dnsmasq configuration

```
showing the commands to check the that dnsmasq is actually running
	sudo systemctl status dnsmasq

also learning commands to check the dnsmasq configuration while being in a terminal
	sudo cat '/etc/dnsmasq.conf'

and the commands to launch the dnsmasq from the ansible controller
	sudo su ansible
	cd /vagrant/ansible/project-ansible/3-1
	ansible-playbook -i inventory/dev/hosts.ini setup-dnsmasq-server.yml

The ansible playbook for establishing dnsmasq in order to provision a network with an DHCP system can be seen below
----------------------------------------

ubuntu-1            eth0_ip=                  eth0_mac=                     eth1_ip=192.168.100.10                  eth1_mac=08:00:27:FF:FF:A2    ansible_host=192.168.100.10   ansible_port=22
```

below are screenshots showing the necessary configuration steps:

removing the dnsmasq leases:
![alt text](../images/session3/session3_removing_dnsmasq_leases.png "Figure session3_removing_dnsmasq_leases.png")

rerunning the dnsmasq and DHCP services:
![alt text](../images/session3/session3_rerunning_dnsmasq_and_dhcp.png "Figure session3_rerunning_dnsmasq_and_dhcp.png")

running the necessary ansible playbook:
![alt text](../images/session3/session3_running_ansible_playbook.png "Figure session3_running_ansible_playbook.png")

decking the status of dnsmasq:
![alt text](../images/session3/session3_status_check_dnsmasq.png "Figure session3_status_check_dnsmasq.png")

stopping dnsmasq:
![alt text](../images/session3/session3_stopping_dnsmasq.png "Figure session3_stopping_dnsmasq.png")

-----------------------------------------
the vagrant machine is named with a _ becuase vagrant does not allow for machines to be named using - (dashes) in the file we have named it with a dash becuase dns names cannot contain an underscore

the ethner ip and mac are left blank as they are assigned by vagrant when the machine is created

change the address by stopping and rerunning the DNS masq and reassigning DHCP - screenshots can be found inside the images folder inside personal journal.
