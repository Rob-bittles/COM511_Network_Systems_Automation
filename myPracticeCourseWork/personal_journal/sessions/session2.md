[Personal Learning Record](../../personal_journal/personal_journal.md) | [Session Notes](../sessions/README.md) 

Session 2 - Provisioning of servers using Ansible

vagrant usser has no password login - and vagrant ssh relies on privately generated keys that are found in .Vagrantfile

the machines that we have had to provision so far are only containing one NIC (Network Interface Card)

Virtual boc translates that address into a mapped port on the hsots computer's network. Allowing for the virtual machine to talk to the Internet. But it stops the internet from accessing the virtual machines.

We can create a second NIC that is connceted to a Host Only Network - this means that the VMS are capable of talking to each other.

Instead of a DHCP a static IP address for each machine so that we know which machine is mapped to which IP address.


In order to configure macine using Ansible we need to run what is referred to as an "Ansible Playbook" this is a file that is written in yaml (Yet Another Markup Language) - file extension is .yaml / .yml.

This ansible playbook acts in the same (and is the same) as the VagrantFile that we altered in the previous session. The playbook is a set of rules that govern how each machine gets provisioned. We can provision each type of machine (Rocky LinuxL9.06 or different versions of ubuntu) through an Ansible Playbook for each type of machine, or one playbook that covers all of the different types of machines.

BELOW THIS LINE IS AN EXPERT OF WHAT AN APACHE PLAYBOOK LOOKS LIKE 
|------------------------------------------------------------------|
---

- name: Install apache on all web servers
  hosts: all
  become: true
  
  roles:
    - installApache
    
  tasks:
      
    - name: Copy file from controller to remote host
      ansible.builtin.copy:
        src: ./files/examplewebpage.html
        dest: /var/www/html/examplewebpage.html



when working with multiple vm, ensure you exit the vm before trying to ssh into another one - applies when trying to revalidate keys pinging them - Ansible project 1
