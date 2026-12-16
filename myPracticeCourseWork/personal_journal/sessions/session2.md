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


Below are screenshots for what the configuration looks like:

revalidating ssh keys:

![alt text](../images/session2/session2ansible1_sshing_revalidate_keys.png "Figure session2ansible1_sshing_revalidate_keys.png")

running the Ansible playbook:
![alt text](../images/session2/session2ansible2_running_playbook.png "Figure session2ansible2_running_playbook.png")

checking the status of the VM:
![alt text](../images/session2/session2_2_checking_vm_status.png "Figure session2_2_checking_vm_status.png")

logging into the separate VMs:
![alt text](../images/session2/session2_2_logging_into_the_vms.png "Figure
session2_2_logging_into_the_vms.png")

logging into VMs without specific password:
![alt text](../images/session2/session2_2_passowrd_long_specific_vms.png "Figure session2_2_passowrd_long_specific_vms.png")

swapping from one VM into another using ansible controller:
![alt text](../images/session2/session2_2_swapping_vm_from_ansible.png "Figure session2_2_swapping_vm_from_ansible.png")

switching into the ansible controller VM:
![alt text](../images/session2/session2_2_switching_into_ansible_vm.png "Figure session2_2_switching_into_ansible_vm.png")

copying the generated Apache webpage:
![alt text](../images/session2/session2_copy_webpage_apache_vm.png "Figure session2_copy_webpage_apache_vm.png")

seeing the copied web page in the files:
![alt text](../images/session2/session2_rocky_linux_apache_vm_webpage.png "Figure session2_rocky_linux_apache_vm_webpage.png")

showing that Apache is running:
![alt text](../images/session2/session2_vm_running_apache.png "Figure session2_vm_running_apache.png")
