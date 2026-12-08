[Personal Learning Record](../../personal_journal/personal_journal.md) | [Session Notes](../sessions/README.md)

session 8 -  Kubernetes



usually deployed across multiple VM's with one or more control nodes and a cluster of work nodes



control plane - manages the overall cluster state scheduling decisions and API requests - includes components like API server, etcd (Key value store), Scheduler, and Controller Managers



worker nodes - physical or Virtual machines that run the application containers - each node runes a kubelet (node agent), a container runtime (containerd or CRI-O), and kube-proxy for networking

if you select show Kubernetes and then run docker ps it will showing the running Kubernetes containers and then your own project



pod - the smallest deployable unit in Kubernetes, holds on or more tightly coupled container sharing storage and network resources


service - an abstraction that defined a logical set of Pods and a stable way to expose them via a single IP address or DNS name


deployment - declarative resource that manages ReplicaSets to handle automated rollouts, rollbacks and scaling of application replicas


declarative model - define the desired state of the application in config files (YAML typically) and kubernetes continuously reconciles the actual state to match it



kubeadm is the original way Docker Desktop provided Kubernetes. it offers one worker node

kind (Kubernetes in Docker) - tool for a running local Kubernetes clusters using Docker Container "nodes"



PRIMARY BENEFITS
self healing - auto restarts failed containers, replaces unhealthly nodes and reschedules pods
autoscaling - horizontally scales application replicas up or down based on CPU, memory or custom metrics
load balancing \& service discovery - auto distributes network traffic across healthy pods
portability - Runs consistently across on-premises servers, hybrid set ups and public clouds (AWS, Google Cloud, and Azure)





Simple kubectl commands 

kubectl create deployments nginx --image-nginx - command to run a deployments (on or more nodes)



kubectl get pods - looks at the pods that are in deployment



kubectl get all - provides more details on our running system - shows pods, services, deployments and any replica sets



kubectl describe pod - described a particular pod allows us to see detail of the pods and its lifecycle events



