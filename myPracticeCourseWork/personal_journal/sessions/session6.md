[Personal Learning Record](../../personal_journal/personal_journal.md) | [Session Notes](../sessions/README.md)

session 6 - Docker Orchestration with Docker Compose



if we need to install several components and have them work together deliver a product application we can use Docker Compose, this allows containers to be run in a common application. In many instances Docker Compose is all that is needed for a local lab or run a system in production.



for large more complex cloud based systems Kubernetes are the more popular and more effective choice but for smaller apps these are overkill. 



Because Docker Compose has been deprecated in order for Kubernetes it is not that popular, but still a strong contender, there are a couple of other options now such as Amazon Elastic Container Service, and Azure.



In this session we are running multiple containers and in order to see all of the containers that we have running at the same moment we can run DOCKER COMPOSE PS



and if we wish to see the logs of a specific container we can run a command DOCKER COMPOSE LOGS -F <CONTAINER NAME>



