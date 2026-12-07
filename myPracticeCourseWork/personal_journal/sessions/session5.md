[Personal Learning Record](../../personal_journal/personal_journal.md) | [Session Notes](../sessions/README.md)

session 5 - Docker and Containerisation



containers and software like Docker that enable containerisation allow for a more efficient deployment of device configurations that we were handling last week with Ansible.



any application running inside a container appears to have the same environment as it would have if it was running on an OS on a virtual machine. Instead of configurating multiple VMs we can establish multiple and separate containers that can communicate within the same VM - shares the same resources of the underlying OS. There are more benefits around containers as well and these are



Speed - containers spin up inside seconds - they don't boot a fuel guest operating system

Efficiency - consume fewer system resources than VMs, allowing higher density on the same hardware

consistency - eliminates the works on any machine problem by standardizing the execution across development, testing and production.



Docker containers use a COPY ON WRITE file system allows for containers to be built up in layers - start from a base Ubuntu system and install any software needed for a new container



in order to build a container using Docker - start docker desktop and then run commands using Windows Powershell. This can be done with the command - DOCKER BUILD -T MY-APACHE



Once the container has finished building we can the container using the command. DOCKER RUN -D -P 80081:80 --NAME APACHE-1 MY-APACHE. This command tells Docker to run the image, and then setting what port to forward the information to so that we can access it from the internet and the URL http://localhost:8081/



in order to run a second command all we have to do is to change the name of the container we wish to run and its running.



To remove a specific container we can run DOCKER RM <containers name / id>

To remove all the docker containers we can be run DOCKER CONTAINER PRUNE

