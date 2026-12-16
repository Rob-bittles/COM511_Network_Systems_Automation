[Personal Learning Record](../../personal_journal/personal_journal.md) | [Session Notes](../sessions/README.md)

Session 4 - Automated Bare Metal deployment

For this session we will be using PXE (Preboot Execution Enviromnet) - this is what allows for a device to boot over a network - without needing a local drive or an OS (operating system), particularly useful when the internal storage has failed, the device is new, or your trying to configure a new regional office each week.

During a pxe boot two protocols work in tandem these are DHCP and TFTP, there function is below

steps of a pxe boot

1. firmware checks the boot order, if PXE is listed control is handed over to the NIC (Network Interface Card)
2. DHCP discovery - broadcasts a request - not only for an IP but also for boot file instructions
these include, TFTP server address and the name of the NBP (Network Bootstrap Program)

3)The boot file is downloaded using TFTP
4) Once the NBP is in memory it is executed by the system.

This will be crucial for SCC because it makes the provisioning of a server on the regional offices efficient with minimal overhead, without creating any configuration differences between the sites.

During the pxe reboot that is necessary to log into Ubuntu instead of Rocky Linux (as this was previously installed on the hard disk). An error was encountered that meant that we were unable to find attached network devices like was supposed to happen so we changed the VM Settings to install form the hard disk instead of the Network devices. This is what allowed us to log into the ubuntu machine.

Below are screenshots that Showcase the PXE boot installation process:

showing the PXE boot guy where we can select a HTTP pxe boot:
![alt text](../images/session4/PXE_gui.png "Figure PXE_gui.png")


Screenshot showcasing the installation process of the Linux kernel:
![alt text](../images/session4/linux_kernel.png "Figure  linux_kernel.png")

screenshot showcasing the installation of the ubuntu machine:
![alt text](../images/session4/subiquity.png "Figure subiquity.png")


screenshot showcasing Ubuntu has been installed and can be logged into:
![alt text](../images/session4/ubuntu_login_pxe.png "Figure ubuntu_login_pxe.png")
ubuntu_login_pxe

