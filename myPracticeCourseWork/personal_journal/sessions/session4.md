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



There is a screenshot of what a PXE boot option looks like that is contained within this file path in the Git Repo

COM511\_Network\_Systems\_Automation\\myPracticeCourseWork\\personal\_journal\\images



