[Personal Learning Record](../../personal_journal/personal_journal.md) | [Session Notes](../sessions/README.md) 

Session 1

Vagrant is an open source tool made by HashiCorp - allows for easier creation, managing portable, reproducible development environments using VMs - it works very similar to docker compose.

vagrant can work with Docker Compose as well as other tools like, VMware, KVM - virtual box is the most sensible - all the documentation is written for Virtual Box.

When creating a VM we need to ensure that there is a vagrant file, this can be created using this command - vagrant init bento/rockylinux-9.6 -- box version 202510.26.0
	of course the type of Linux etc will change depending on the OS your using

commonly used commands
```
vagrant up - starts the VM
vagrant ssh - allows a login into the VM
ls /vagrant - allows for the vagrant file to be located and for commands to be inputted into that file
exit - will leave the shell
vagrant box list - lists all of the boxes in the system
vagrant halt - this shutdowns the virtual machine
vagrant suspend - this hibernates the machine
vagrant destroy - destroys the VM
```

Running a VM:
![alt text](../images/session1/session1_command_run_vm.png "Figure session1_command_run_vm.png")


Destroying a vm:

![alt text](../images/session1/session1_destory_vm_command.png "Figure session1_destory_vm_command.png")

logging into a vm:

![alt text](../images/session1/session1_log_in_vm.png "Figure session1_log_in_vm.png")

seeing the inject file:

![alt text](../images/session1/session1_seeing_injected_file_command.png "Figure session1_seeing_injected_file_command.png")

Showing the running boxes:

![alt text](../images/session1/session1_show_running_boxes.png "Figure session1_show_running_boxes.png")

Stopping the VM:

![alt text](../images/session1/session1_stopping_the_vm_command.png "Figure session1_stopping_the_vm_command.png")

destroying the VM:

![alt text](../images/session1/session1_destory_vm_command.png "Figure session1_destory_vm_command.png")

exiting the vm:

![alt text](../images/session1/session1_vm_exit_command.png "Figure session1_vm_exit_command.png")


setting up apache inside an ubuntu vm - and altering the necessary commands inside the VM file
the lines that need to be uncommeted in the Vagrantfile are
config.vm.provision "shell", inline: <<SHELL
	apt-get update
	apt-get instally -y apache2
SHELL

tells the VM we spin up to install apache and load it we can check its running with
vagrant ssh
ssytemctl status apache2 - if its running itll say active(running) in green
