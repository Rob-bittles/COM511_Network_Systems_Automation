[Personal Learning Record](../../personal_journal/personal_journal.md) | [Session Notes](../sessions/README.md) 

Session 2 - Provisioning of servers using Ansible

vagrant usser has no password login - and vagrant ssh relies on privately generated keys that are found in .Vagrantfile

the machines that we have had to provision so far are only containing one NIC (Network Interface Card)

Virtual boc translates that address into a mapped port on the hsots computer's network. Allowing for the virtual machine to talk to the Internet. But it stops the internet from accessing the virtual machines.

We can create a second NIC that is connceted to a Host Only Network - this means that the VMS are capable of talking to each other.

Instead of a DHCP a static IP address for each machine so that we know which machine is mapped to which IP address.

