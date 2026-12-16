[Personal Learning Record](../../personal_journal/personal_journal.md) | [Session Notes](../sessions/README.md)



session 9 - Virtual Private Networks - VPN's



VPN is a overlay network that uses network virtualization to extend a private network across a public network such as the internet. Done through the use of encryption and tunnelling protocols. VPN is used to transfer network messages from one network host to another.



Can be site to site (called network to network) which allows a range of sites cross business to be addressed as one private network. Can be used to allow remote users to log into network and access resources as if they were in the office.



SSH can be used to create a simple tunnel vpn. Downside is that it is very limited.



instead there are hardware or software versions such as OpenSense (this was forked from Pfsense because netgate restricted the original open source licence). Opensense provides a packaged version of many of the technologies we have previously discussed including DNS, DHCP and VPNS. In addition, it provides user authentication mechanism, firewall and captive portal.



in order for us to create a vpn to a 'road warrior' - where a phone or laptop connects to a fixed network. 5 Steps need following in order to establish it correctly.



1. we need to go into the WireGuard Instances inside of Opnsense, create an instance and assign it a name, as well as specifying the port and tunnel address
2. within the WireGuard section we need to create a peer (done in the Peers section) set the IP address to one above from the tunnel 
3. enable wireguard and and click apply, inside of interface assignments select wg0 and add and save it, open the new interface, enable it, leave IPv4/IPv6 config as none and save and apply
4. create firewall rules - under WAN set the protocol to UDP, destination to WAN address set the port to the same as step 1 and save and apply
5. set the remote devices tunnel settings so the match the one created in OpnSense configuration.



I have attached images inside of the GitHub for the road warrior task so you can get an idea for what the GUI looks like for Opnsense.



In order to configure a peer to peer VPN we need to follow these 4 steps.

1. create instances on each Opnsense, generate a key pair, set listening port, and set both peers tunnels to the same IP address - save and apply
2. go to VPN wireguard and peers and create both peers, set the previously created IP address as an allowed Ip address, set the endpoint destination address to what was configured in step 1
3. allow the wireguard connection to both WAN firewalls, allows the UDP protocol to pass and set the source to be the peers IP address, set the destination port to the same as step 1 and 2
4. allow the traffic between the two peers - setting the traffic source to be the IP address that was created in step 1

Below are screenshots showing the configuration of Opensense and VPN configuration:

Showcasing the provisioning of opensense being completed:
![alt text](../images/session9/opnsense_bootstrap.png "Figure opnsense_bootstrap.png")

Showcasing what the dashboard of opensense looks like:
![alt text](../images/session9/opnsense_dashboard.png "Figure opnsense_dashboard.png")

Screenshots showing the Firewall rules that have been configured using OpenSense:
![alt text](../images/session9/opnsense_firewall_floating.png "Figure opnsense_firewall_floating.png")
![alt text](../images/session9/opnsense_firewall_LAN.png "Figure opnsense_firewall_LAN.png")

Showcasing where the OpenSense VPN connections can be found:
![alt text](../images/session9/opnsense_vpn_sitetosite.png "Figure opnsense_vpn_sitetosite.png")

Showing the VPN mobile clients:
![alt text](../images/session9/opnsense_vpn_roadwarrior.png "Figure opnsense_vpn_roadwarrior.png")

Showcasing the configuration rules were set for the VPN:
![alt text](../images/session9/vpn_ca.png "Figure vpn_ca.png")

Showcasing the VPN client export from opensense:
![alt text](../images/session9/vpn_client_export.png "Figure vpn_client_export.png")

Showcasing the firewall rules for the open VPN and the wan:
![alt text](../images/session9/vpn_fw_openvpn.png "Figure vpn_fw_openvpn.png")
![alt text](../images/session9/vpn_fw_wan.png "Figure vpn_fw_wan.png")

Showcasing the instance of the VPN configuration:
![alt text](../images/session9/vpn_instance.png "Figure vpn_instance.png")

Showcasing a successful VPN connection and IP configuration
![alt text](../images/session9/VPN_connection.png "Figure VPN_connection.png")
![alt text](../images/session9/vpn_ipconfig.png "Figure vpn_ipconfig.png")

Showcasing that the VPN works and we can ping other devices using the VPN:
![alt text](../images/session9/vpn_ipconfig_2.png "Figure vpn_ipconfig_2.png")

Showcasing the VPN certificate:
![alt text](../images/session9/vpn_user.png "Figure vpn_user.png")
