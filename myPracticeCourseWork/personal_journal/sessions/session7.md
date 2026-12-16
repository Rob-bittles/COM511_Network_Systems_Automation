[Personal Learning Record](../../personal_journal/personal_journal.md) | [Session Notes](../sessions/README.md)

session 7

OpenNMS is the worlds first enterprise and service provider grade service platform that was created using the open source model. It was first published over 20 years ago. It is used for the following purposes

* service providers
* large enterprises - primary network monitoring platform
* small enterprises - reduces IT teams overhead - allows effective monitoring of networks and services
* OEM Vendors - package OpenNMS as an IP mediation layer within their own Network or Element management solution set
Researches and Educators - use OpenNMS for researching or teaching topics In Service Assurance for next generation works.

there is the Meridian and Horizon distributions of OpenNMS

horizon - cutting edge, fast moving distribution of OpenNMS - a new version is released every 3 - 6 months - contains latest tools but no guarantee of backwards compatibility

meridian - hardened long term support version of OpenNMS - a new release annually. Each release is supported for three years post release for bug fixes and security patches. They don't require updating over the 3 year lifespan - more suitable for a production environment



However, there are some other monitoring applications that we can use instead of OpenNMS depending on what suits SCC's requirements better, these are Prometheus, ELK - Elastic Search, Log Stash, Kibana as well as Zabbix.



However, OpenNMS and Ansible SemaphoreUI are open source and work with Docker Compose - this would lead to a reduction in the administrative overhead that SCC will need while configuring other original offices. 



OpenNMS is a world first enterprise and service provider grade service assurance platform created using the open source model - it was first published over 20 years ago on an sourceforge opennms project. OpenNMS is used for a variety of services such as - 

Service providers - multiple instances of OpenNMS as a service assurance components within their operations original support stack

Large Enterprises - relies upon OpenNMS as their primary network monitoring platform for very large scale enterprise networks

Small enterprises - significantly reduce the work load for IT teams by monitoring their networks and services using OpenNMS

OEM vendors - package OpenNMS as an IP mediation layer within their own Network or Element management solution set

Researches and Educators - leverages OpenNMS for researching or teaching topics in Service Assurance for next generation networks.



There is extensive documentation for OpenNMS that has a dedicated webpage, there is documentation for both Meridian and Horizon



Horizon is cutting edge fast moving and unsupported distribution of OpenNMS - new release are out every 3-6 months. Horizon will always have the latest features as it is the development stream, there is no guarantee of backwards compatibility of API's or configurations between Horizon releases.



Meridian - hardened long term supported version of OpenNMS, there is a new release each year and each major release is supported for 3 years through point release providing bug fixes or security patches. Meridians do not need updating over the 3 year life of the platform.



RedHat Ansible - commercial enterprise version of Ansible, developed and supported by RedHat - dashboard and user interface and rest API to help teams scale and control their IT automation - provides these key features:

Web UI and dashboard - replace the CLI with visual console for real time node monitoring and job tracking

Role-Based Access Control (RBAC) - manages user and team permissions, features integration of LDAP and Active Directory

Job Scheduling - automates and repeats playbook runs or inventory syncs

Workflows - chains multiple playbooks together into complex, multi step automated processes

Centralised Credentials - Securely stores and manages access keys, SSH credentials, and cloud tokens with exposing them to users



Semaphore is an open source self hosted web interface and API control center designed to manage and run DevOps automation tools. It has a specific documentation page. 


below are the screenshots showcasing the functionality of OpenNMS and Ansible semaphore.

Below are the screenshots for OpenNMS:

building the necessary docker image to run openNMS:
![alt text](../images/session7/7-1/dockerup.png "Figure dockerup.png")

below is a screenshot showing what OpenNMS window looks like
![alt text](../images/session7/7-1/openms.png "Figure openms.png")

showcasing the necessary steps to show what how a node is created:
![alt text](../images/session7/7-1/minion.png "Figure minion.png")

showcasing the view of all the current nodes that openNMS is monitoring:
![alt text](../images/session7/7-1/nodes.png "Figure nodes.png")

showcasing the created node "minion" can be pinged:
![alt text](../images/session7/7-1/minionPing.png "Figure minionPing.png")

showing the configuration of the docker container:
![alt text](../images/session7/7-1/showconfig.png "Figure showconfig.png")

below are screenshots for semaphore showing its functionality:

showcasing that semaphore has been built inside docker:
![alt text](../images/session7/7-2/sempahore.png "Figure sempahore.png")

showcasing what the semaphore task board looks like to monitor the projects:

![alt text](../images/session7/7-2/sempahoreTask.png "Figure sempahoreTask.png")
sempahoreTask
