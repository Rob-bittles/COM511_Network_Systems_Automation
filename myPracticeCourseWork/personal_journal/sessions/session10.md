[Personal Learning Record](../../personal_journal/personal_journal.md) | [Session Notes](../sessions/README.md)



Session 10 - GNS3



GNS3 is a piece of software that allows for the emulation, configuration, testing, and troubleshooting of networks. This makes it an incredibly useful tool for solving issues both on real networks without compromising the network configuration. As well as learning and testing how to set up and configure network configurations either before you start a project or are learning network configuration.





GNS3 has been around for over a decade, and it is still actively supported and being developed upon.

However one small issue with GNS3 is that it requires you to download routers onto your machine before you can utilise them in the GNS3 server. This posed a challenge when we were attempting to use GNS3 through a virtual machine. This is the same issues that can be encountered by network engineers if they are problem shooting a regional office.





This lab showed how we can create networks using GNS3, and how it can be used to configure routers and allow for the communication between the devices on the network or on different sites. This is useful for understanding how the SCC network will operate and why the need for automation is so important.



Below are some screenshots showcasing GNS3:

Showcasing the VM that is running GNS3 spinning up:
![alt text](../images/session10/Vagrant_GNS3_upp.png "Figure Vagrant_GNS3_upp.png")

showcasing a successful connection to the GNS3 inside the VM:
![alt text](../images/session10/Remote_connection_success.png "Figure Remote_connection_success.png")

Showcasing the importing the necessary c7200 router:
![alt text](../images/session10/Router_Import.png "Figure Router_Import.png")

Showcasing the network configuration created in GNS3:
![alt text](../images/session10/network_setup.png "Figure network_setup.png")

Showcasing the router configuration:
![alt text](../images/session10/Router_Config.png "Figure Router_Config.png")

Showcasing pinging the router and utilising SSH:
![alt text](../images/session10/Router_ping&ssh.png "Figure Router_ping&ssh.png")

Showcasing running the Ansible playbook and configuring a banner and loopback interface:
![alt text](../images/session10/ansible_idempotency.png "Figure ansible_idempotency.png")

Showcasing the facts related the Ansible playbook that we have just run:
![alt text](../images/session10/ansible_yml&ini_run.png "Figure ansible_yml&ini_run.png")
