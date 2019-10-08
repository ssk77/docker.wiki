**KUBERNETES: AN OVERVIEW**

**_What is Kubernetes?_**

Kubernetes is a container orchestrator to provision, manage, and scale applications. In other words, Kubernetes allows you to manage the lifecycle of containerized applications within a cluster of nodes.

**Kubernetes Architecture**

Kubernetes cluster consists of at least one master and multiple compute nodes. The master is responsible for exposing the application program interface (API), scheduling the deployments and managing the overall cluster. Each node runs a container runtime, such as Docker, along with an agent that communicates with the master. 
The node also runs additional components for logging, monitoring, service discovery and optional add-ons. Nodes are the workhorses of a Kubernetes cluster. They expose compute, networking and storage resources to applications. Nodes can be virtual machines (VMs) running in a cloud or bare metal servers running within the data center.

At its core, Kubernetes is a data store (etcd). The declarative model is stored in the data store as objects, that means when you say I want 5 instances of a container then that request is stored into the data store. This information change is watched and delegated to Controllers to take action. Controllers then react to the model and attempt to take action to achieve the desired state. The power of Kubernetes is in its simplistic model.

As shown, API server is a simple HTTP server handling create/read/update/delete(CRUD) operations on the data store. Then the controller picks up the change you wanted and makes that happen. Controllers are responsible for instantiating the actual resource represented by any Kubernetes resource. These actual resources are what your application needs to allow it to run successfully.

architecture diagram
![kubernetes_arch](https://user-images.githubusercontent.com/12938723/65451988-e8c41480-de5d-11e9-903f-e6c4406e3fe3.png)

**Kubernetes resource model**

Kubernetes Infrastructure defines a resource for every purpose. Each resource is monitored and processed by a controller. When you define your application, it contains a collection of these resources. This collection will then be read by Controllers to build your applications actual backing instances. Some of resources that you may work with are listed below for your reference, for a full list you should go to https://kubernetes.io/docs/concepts/. In this class we will only use a few of them, like Pod, Deployment, etc.

Config Maps holds configuration data for pods to consume.\
Daemon Sets ensure that each node in the cluster runs this Pod.\
Deployments defines a desired state of a deployment object. \
Events provides lifecycle events on Pods and other deployment objects \
Endpoints allows a inbound connections to reach the cluster services \
Ingress is a collection of rules that allow inbound connections to reach the cluster services \
Jobs creates one or more pods and as they complete successfully the job is marked as completed.\
Node is a worker machine in Kubernetes \
Namespaces are multiple virtual clusters backed by the same physical cluster \
Pods are the smallest deployable units of computing that can be created and managed in Kubernetes. \
Persistent Volumes provides an API for users and administrators that abstracts details of how storage is provided from how it is consumed. \
Replica Sets ensures that a specified number of pod replicas are running at any given time. \
Secrets are intended to hold sensitive information, such as passwords, OAuth tokens, and ssh keys. \
Service Accounts provides an identity for processes that run in a Pod. \
Services is an abstraction which defines a logical set of Pods and a policy by which to access them - sometimes called a micro-service. \
Stateful Sets is the workload API object used to manage stateful applications. \
and more...

_Relationship of pods, nodes, and containers_
![](https://user-images.githubusercontent.com/12938723/65452052-098c6a00-de5e-11e9-82b0-45f4d90bdcb5.jpg)

Kubernetes does not have the concept of an application. It has simple building blocks that you are required to compose. Kubernetes is a cloud-native platform where the internal resource model is the same as the end user resource model.

**Key resources**

A Pod is the smallest object model that you can create and run. You can add labels to a pod to identify a subset to run operations on. When you are ready to scale your application you can use the label to tell Kubernetes which Pod you need to scale. A Pod typically represent a process in your cluster. Pods contain at least one container that runs the job and additionally may have other containers in it called sidecars for monitoring, logging, etc. Essentially a Pod is a group of containers.

When we talk about an application, we usually refer to a group of Pods. Although an entire application can be run in a single Pod, we usually build multiple Pods that talk to each other to make a useful application. We will see why separating the application logic and backend database into separate Pods will scale better when we build an application shortly.

Services define how to expose your app as a DNS entry to have a stable reference. We use query based selector to choose which pods are supplying that service.

The user directly manipulates resources via yaml: $ kubectl (create|get|apply|delete) -f myResource.yaml

Kubernetes provides us with a client interface through ‘kubectl’. Kubectl commands allow you to manage your applications, manage cluster and cluster resources, by modifying the model in the data store.

_Kubernetes application deployment workflow_
![](https://user-images.githubusercontent.com/12938723/65452086-190bb300-de5e-11e9-83a0-6ba1e1157ae0.png)


# **deployment workflow** 
_**Client/master**_
1. User via "kubectl" deploys a new application. 

2. Kubectl sends the request to the API Server.

**_On Master_**

3. **API server** receives the request and stores it in the **data store (etcd).** 
> Once the request is written to data store, the API server is done with the request.

4. **Watchers** detects the resource changes and send a notification to the **controller** to act upon it.

5. The **controller** detects the new app and creates new pods to match the desired number# of instances. Any changes to the stored model will be picked up to create or delete Pods.

6. The **scheduler** assigns new pods to a Node based on criteria. 

7. The **scheduler** makes decisions to run Pods on specific Nodes in the cluster. Scheduler modifies the model with the node information.

**_Workers/Nodes_**

8. **Kubelet on a node** detects a pod with an assignment to itself and deploys the requested containers via the container runtime (e.g. Docker). Each Node watches the storage to see what pods it is assigned to run. It takes necessary actions on resource assigned to it like create/delete Pods.

9. **Kubeproxy** manages network traffic for the pods – including service discovery and load-balancing. Kubeproxy is responsible for communication between Pods that want to interact.


A pod is a collection of one or more containers. The pod serves as Kubernetes’ core unit of management. Pods act as the logical boundary for containers sharing the same context and resources. The grouping mechanism of pods make up for the differences between containerization and virtualization by making it possible to run multiple dependent processes together. At runtime, pods can be scaled by creating replica sets, which ensure that the deployment always runs the desired number of pods.

Replica sets deliver the required scale and availability by maintaining a pre-defined set of pods at all times. A single pod or a replica set can be exposed to internal or external consumers via services. Services enable the discovery of pods by associating a set of pods to a specific criterion. Pods are associated to services through key-value pairs called labels and selectors. Any new pod with labels that match the selector will automatically be discovered by the service. This architecture provides a flexible, loosely-coupled mechanism for service discovery.

Figure 3: The master is responsible for exposing the API, scheduling the deployments and managing the overall cluster. 
Figure 3: The master is responsible for exposing the API, scheduling the deployments and managing the overall cluster.

The definition of Kubernetes objects, such as pods, replica sets and services, are submitted to the master. Based on the defined requirements and availability of resources, the master schedules the pod on a specific node. The node pulls the images from the container image registry and coordinates with the local container runtime to launch the container.

etcd is an open source, distributed key-value database from CoreOS, which acts as the single source of truth (SSOT) for all components of the Kubernetes cluster. The master queries etcd to retrieve various parameters of the state of the nodes, pods and containers.

This architecture of Kubernetes makes it modular and scalable by creating an abstraction between the applications and the underlying infrastructure.

Figure 4: Nodes expose compute, networking and storage resources to applications.
Figure 4: Nodes expose compute, networking and storage resources to applications.

**Key Design Principles**

Kubernetes is designed on the principles of scalability, availability, security and portability. It optimizes the cost of infrastructure by efficiently distributing the workload across available resources. This section will highlight some of the key attributes of Kubernetes.

**Workload Scalability**

Applications deployed in Kubernetes are packaged as microservices. These microservices are composed of multiple containers grouped as pods. Each container is designed to perform only one task. Pods can be composed of stateless containers or stateful containers. Stateless pods can easily be scaled on-demand or through dynamic auto-scaling. Kubernetes 1.4 supports horizontal pod auto-scaling, which automatically scales the number of pods in a replication controller based on CPU utilization. Future versions will support custom metrics for defining the auto-scale rules and thresholds.

Hosted Kubernetes running on Google Cloud also supports cluster auto-scaling. When pods are scaled across all available nodes, Kubernetes coordinates with the underlying infrastructure to add additional nodes to the cluster.

An application that is architected on microservices, packaged as containers and deployed as pods can take advantage of the extreme scaling capabilities of Kubernetes. Though this is mostly applicable to stateless pods, Kubernetes is adding support for persistent workloads, such as NoSQL databases and relational database management systems (RDBMS), through pet sets; this will enable scaling stateless applications such as Cassandra clusters and MongoDB replica sets. This capability will bring elastic, stateless web tiers and persistent, stateful databases together to run on the same infrastructure.

**High Availability**

Contemporary workloads demand availability at both the infrastructure and application levels. In clusters at scale, everything is prone to failure, which makes high availability for production workloads strictly necessary. While most container orchestration engines and PaaS offerings deliver application availability, Kubernetes is designed to tackle the availability of both infrastructure and applications.

On the application front, Kubernetes ensures high availability by means of replica sets, replication controllers and pet sets. Operators can declare the minimum number of pods that need to run at any given point of time. If a container or pod crashes due to an error, the declarative policy can bring back the deployment to the desired configuration. Stateful workloads can be configured for high availability through pet sets.

For infrastructure availability, Kubernetes has support for a wide range of storage backends, coming from distributed file systems such as network file system (NFS) and GlusterFS, block storage devices such as Amazon Elastic Block Store (EBS) and Google Compute Engine persistent disk, and specialized container storage plugins such as Flocker. Adding a reliable, available storage layer to Kubernetes ensures high availability of stateful workloads.

Each component of a Kubernetes cluster — etcd, API server, nodes— can be configured for high availability. Applications can take advantage of load balancers and health checks to ensure availability.

**Security**

Security in Kubernetes is configured at multiple levels. The API endpoints are secured through transport layer security (TLS), which ensures the user is authenticated using the most secure mechanism available. Kubernetes clusters have two categories of users — service accounts managed directly by Kubernetes, and normal users assumed to be managed by an independent service. Service accounts managed by the Kubernetes API are created automatically by the API server. Every operation that manages a process running within the cluster must be initiated by an authenticated user; this mechanism ensures the security of the cluster.

Applications deployed within a Kubernetes cluster can leverage the concept of secrets to securely access data. A secret is a Kubernetes object that contains a small amount of sensitive data, such as a password, token or key, which reduces the risk of accidental exposure of data. Usernames and passwords are encoded in base64 before storing them within a Kubernetes cluster. Pods can access the secret at runtime through the mounted volumes or environment variables. The caveat is that the secret is available to all the users of the same cluster namespace.

To allow or restrict network traffic to pods, network policies can be applied to the deployment. Network policy in Kubernetes is a specification of how selections of pods are allowed to communicate with each other and with other network endpoints. This is useful to obscure pods in a multi-tier deployment that shouldn’t be exposed to other applications.

**Portability**

Kubernetes is designed to offer freedom of choice when choosing operating systems, container runtimes, processor architectures, cloud platforms and PaaS.

A Kubernetes cluster can be configured on mainstream Linux distributions, including CentOS, CoreOS, Debian, Fedora, Red Hat Linux and Ubuntu. It can be deployed to run on local development machines; cloud platforms such as AWS, Azure and Google Cloud; virtualization environments based on KVM, vSphere and libvirt; and bare metal. Users can launch containers that run on Docker or rkt runtimes, and new container runtimes can be accommodated in the future.

Through federation, it’s also possible to mix and match clusters running across multiple cloud providers and on-premises. This brings the hybrid cloud capabilities to containerized workloads. Customers can seamlessly move workloads from one deployment target to the other. We will discuss the hybrid architecture in the next section.


============================================================================================
**Kubernetes Cheat Sheet**

**What is Kubernetes?**

Kubernetes is a platform for managing containerized workloads. Kubernetes orchestrates computing, networking and storage to provide seamless portability across infrastructure providers.

**kubectl apply vs kubectl create**
apply - makes incremental changes \
create - overwrites all changes \

**Viewing Resource Information**

**Nodes**

> kubectl get no

> kubectl get no -o wide

> kubectl describe no

> kubectl get no -o yaml

> kubectl get node --selector=[label _name]

> kubectl get nodes -o jsonpath='{.items[*].status.addresses [?(@.type=="External IP")].address}'

> kubectl top node [node_name]

**Pods**

> kubectl get po

> kubectl get po -o wide

> kubectl describe po

> kubectl get po --show-labels

> kubectl get po -l app=nginx

> kubectl get po -o yaml

> kubectl get pod [pod_name] -o yaml --export

> kubectl get pod [pod_name] -o yaml --export > nameoffile.yaml

> kubectl get pods --field-selector status.phase=Running Namespaces

> kubectl get ns

> kubectl get ns -o yaml

> kubectl describe ns

**Deployments**

kubectl get deploy

kubectl describe deploy

kubectl get deploy -o wide

kubectl get deploy -o yaml


**Services**

kubectl get svc

kubectl describe svc

kubectl get svc -o wide

kubectl get svc -o yaml

kubectl get svc --show-labels

**DaemonSets**

kubectl get ds

kubectl get ds --all-namespaces

kubectl describe ds [daemonset_name] -n [namespace_name]

kubectl get ds [ds_name] -n[ns_name] -o yaml Events

kubectl get events

kubectl get events -n kube-system

kubectl get events -w Logs

kubectl logs [pod_name]

kubectl logs --since=1h [pod_name]

kubectl logs --tail =20 [pod_name]

kubectl logs -f -c [container_name] [pod_name]

kubectl logs [pod_name] > pod.log


**ServiceAccounts**

kubectl get sa

kubectl get sa - o yaml

kubectl get serviceaccounts default -o yaml > ./sa.yaml

kubectl replace serviceaccount default -f ./sa.yaml


**ReplicaSets**

kubectl get rs

kubectl describe rs

kubectl get rs -o wide

kubectl get rs -o yaml


**Roles**

kubectl get roles --all-namespaces

kubectl get roles --all-namespaces -o yaml

**Secrets**

kubectl get secrets

kubectl get secrets --all-namespaces

kubectl get secrets -o yaml

**ConfigMaps**
_ConfigMap allows you to share files between containers inside a Pod. Since, Container files are ephemeral, which can be problematic for some applications. Should a container be restarted the files will be lost. ConfigMap is basically a set of key-value pairs. This data can be made available so that a Pod
can read the data as environment variables or configuration data. A ConfigMap is similar to a **Secret**,

There are three different ways a ConfigMap can ingest data, from a literal value, from a file or from a directory of files.

kubectl get cm

kubectl get cm --all-namespaces

kubectl get cm --all-namespaces -o yaml

**Ingress**

kubectl get ing

kubectl get ing --all-namespaces

**PersistentVolume**
PVs are resources in the cluster. PVCs are requests for those resources and also act as claim checks to the resource.

So a _**persistent volume (PV)**_ is the "physical" volume on the host machine that stores your persistent data. A _**persistent volume claim (PVC)**_ is a request for the platform to create a PV for you, and you attach PVs to your pods via a PVC.

Something akin to

Pod -> PVC -> PV -> Host machine

kubectl get pv

kubectl describe pv

**PersistentVolumeClaim**

kubectl get pvc

kubectl describe pvc


***


**Cluster Introspection**

kubectl get services                # List all services 

kubectl get pods                    # List all pods

kubectl get nodes -w                # Watch nodes continuously

kubectl version                     # Get version information

kubectl cluster-info                # Get cluster information

kubectl config view                 # Get the configuration

kubectl describe node <node>        # Output information about a node


**Pod and Container Introspection**

kubectl get pods                         # List the current pods

kubectl describe pod <name>              # Describe pod <name>

kubectl get rc                           # List the replication controllers

kubectl get rc --namespace="<namespace>" # List the replication controllers in <namespace>

kubectl describe rc <name>               # Describe replication controller <name>

kubectl get svc                          # List the services

kubectl describe svc <name>              # Describe service <name>


**Interacting with Pods**

kubectl run <name> --image=<image-name>                             # Launch a pod called <name> 
                                                                    # using image <image-name>

kubectl create -f <manifest.yaml>                                   # Create a service described 
                                                                    # in <manifest.yaml>

kubectl scale --replicas=<count> rc <name>                          # Scale replication controller 
                                                                    # <name> to <count> instances

kubectl expose rc <name> --port=<external> --target-port=<internal> # Map port <external> to 
                                                                    # port <internal> on replication 
                                                                    # controller <name>

**Stopping Kubernetes**

kubectl delete pod <name>                                         # Delete pod <name>

kubectl delete rc <name>                                          # Delete replication controller <name>

kubectl delete svc <name>                                         # Delete service <name>

kubectl drain <n> --delete-local-data --force --ignore-daemonsets # Stop all pods on <n>

kubectl delete node <name>                                        # Remove <node> from the cluster


**Debugging**

kubectl exec <service> <command> [-c <$container>] # execute <command> on <service>, optionally 
                                                   # selecting container <$container>

kubectl logs -f <name> [-c <$container>]           # Get logs from service <name>, optionally
                                                   # selecting container <$container>

watch -n 2 cat /var/log/kublet.log                 # Watch the Kublet logs

kubectl top node                                   # Show metrics for nodes

kubectl top pod                                    # Show metrics for pods


**Administration**

kubeadm init                                              # Initialize your master node

kubeadm join --token <token> <master-ip>:<master-port>    # Join a node to your Kubernetes cluster

kubectl create namespace <namespace>                      # Create namespace <name>

kubectl taint nodes --all node-role.kubernetes.io/master- # Allow Kubernetes master nodes to run pods

kubeadm reset                                             # Reset current state

kubectl get secrets                                       # List all secrets


***


**Kubectl Autocomplete**

source <(kubectl completion bash) # setup autocomplete in bash, bash-completion package should be installed first.

source <(kubectl completion zsh)  # setup autocomplete in zsh

**Kubectl Context and Configuration**

Set which Kubernetes cluster kubectl communicates with and modify configuration information. See Authenticating Across Clusters with kubeconfig documentation for detailed config file information.

kubectl config view # Show Merged kubeconfig settings.

**use multiple kubeconfig files at the same time and view merged config**

KUBECONFIG=~/.kube/config:~/.kube/kubconfig2 kubectl config view

**# Get the password for the e2e user**
kubectl config view -o jsonpath='{.users[?(@.name == "e2e")].user.password}'

kubectl config current-context              # Display the current-context

kubectl config use-context my-cluster-name  # set the default context to my-cluster-name

**# add a new cluster to your kubeconf that supports basic auth**

kubectl config set-credentials kubeuser/foo.kubernetes.com --username=kubeuser --password=kubepassword

**# set a context utilizing a specific username and namespace.**
kubectl config set-context gce --user=cluster-admin --namespace=foo \
  && kubectl config use-context gce

**Creating Objects**

Kubernetes manifests can be defined in json or yaml. The file extension .yaml, .yml, and .json can be used.

kubectl create -f ./my-manifest.yaml           # create resource(s)

kubectl create -f ./my1.yaml -f ./my2.yaml     # create from multiple files

kubectl create -f ./dir                        # create resource(s) in all manifest files in dir

kubectl create -f https://git.io/vPieo         # create resource(s) from url

kubectl run nginx --image=nginx                # start a single instance of nginx

kubectl explain pods,svc                       # get the documentation for pod and svc manifests


**# Create multiple YAML objects from stdin**

$ cat <<EOF | kubectl create -f -
apiVersion: v1
kind: Pod
metadata:
  name: busybox-sleep
spec:
  containers:
  - name: busybox
    image: busybox
    args:
    - sleep
    - "1000000"
---
apiVersion: v1
kind: Pod
metadata:
  name: busybox-sleep-less
spec:
  containers:
  - name: busybox
    image: busybox
    args:
    - sleep
    - "1000"
EOF


**# Create a secret with several keys**

$ cat <<EOF | kubectl create -f -
apiVersion: v1
kind: Secret
metadata:
  name: mysecret
type: Opaque
data:
  password: $(echo "s33msi4" | base64)
  username: $(echo "jane" | base64)
EOF



**Viewing, Finding Resources**

_**# Get commands with basic output**_
$ kubectl get services                          # List all services in the namespace

$ kubectl get pods --all-namespaces             # List all pods in all namespaces

$ kubectl get pods -o wide                      # List all pods in the namespace, with more details

$ kubectl get deployment my-dep                 # List a particular deployment

_**# Describe commands with verbose output**_
$ kubectl describe nodes my-node

$ kubectl describe pods my-pod

$ kubectl get services --sort-by=.metadata.name # List Services Sorted by Name

_**# List pods Sorted by Restart Count**_
$ kubectl get pods --sort-by='.status.containerStatuses[0].restartCount'

_**# Get the version label of all pods with label app=cassandra**_
$ kubectl get pods --selector=app=cassandra rc -o \
  jsonpath='{.items[*].metadata.labels.version}'

_**# Get ExternalIPs of all nodes**_
$ kubectl get nodes -o jsonpath='{.items[*].status.addresses[?(@.type=="ExternalIP")].address}'

**_# List Names of Pods that belong to Particular RC_**
# "jq" command useful for transformations that are too complex for jsonpath
$ sel=${$(kubectl get rc my-rc --output=json | jq -j '.spec.selector | to_entries | .[] | "\(.key)=\(.value),"')%?}
$ echo $(kubectl get pods --selector=$sel --output=jsonpath={.items..metadata.name})

_**# Check which nodes are ready**_
$ JSONPATH='{range .items[*]}{@.metadata.name}:{range @.status.conditions[*]}{@.type}={@.status};{end}{end}' \
 && kubectl get nodes -o jsonpath=$JSONPATH | grep "Ready=True"

_**Updating Resources**_

$ kubectl rolling-update frontend-v1 -f frontend-v2.json           # Rolling update pods of frontend-v1

$ kubectl rolling-update frontend-v1 frontend-v2 --image=image:v2  # Change the name of the resource and update the image

$ kubectl rolling-update frontend --image=image:v2                 # Update the pods image of frontend

$ kubectl rolling-update frontend-v1 frontend-v2 --rollback        # Abort existing rollout in progress

$ cat pod.json | kubectl replace -f -                              # Replace a pod based on the JSON passed into stdin

_**# Force replace, delete and then re-create the resource. Will cause a service outage.**_
$ kubectl replace --force -f ./pod.json

_**# Create a service for a replicated nginx, which serves on port 80 and connects to the containers on port 8000**_
$ kubectl expose rc nginx --port=80 --target-port=8000

**_# Update a single-container pod's image version (tag) to v4_**
$ kubectl get pod mypod -o yaml | sed 's/\(image: myimage\):.*$/\1:v4/' | kubectl replace -f -

$ kubectl label pods my-pod new-label=awesome                      # Add a Label

$ kubectl annotate pods my-pod icon-url=http://goo.gl/XXBTWq       # Add an annotation

$ kubectl autoscale deployment foo --min=2 --max=10                # Auto scale a deployment "foo"


**Patching Resources**
**Patch a resource(s) with a strategic merge patch.**

$ kubectl patch node k8s-node-1 -p '{"spec":{"unschedulable":true}}' # Partially update a node

**# Update a container's image; spec.containers[*].name is required because it's a merge key**
$ kubectl patch pod valid-pod -p '{"spec":{"containers":[{"name":"kubernetes-serve-hostname","image":"new image"}]}}'

**# Update a container's image using a json patch with positional arrays**
$ kubectl patch pod valid-pod --type='json' -p='[{"op": "replace", "path": "/spec/containers/0/image", "value":"new image"}]'

**Editing Resources**
_**The edit any API resource in an editor.**_

$ kubectl edit svc/docker-registry                      # Edit the service named docker-registry

$ KUBE_EDITOR="nano" kubectl edit svc/docker-registry   # Use an alternative editor

**Scaling Resources**
$ kubectl scale --replicas=3 rs/foo                                 # Scale a replicaset named 'foo' to 3

$ kubectl scale --replicas=3 -f foo.yaml                            # Scale a resource specified in "foo.yaml" to 3

$ kubectl scale --current-replicas=2 --replicas=3 deployment/mysql  # If the deployment named mysql's current size is 2, scale mysql to 3

$ kubectl scale --replicas=5 rc/foo rc/bar rc/baz                   # Scale multiple replication controllers

**Deleting Resources**
$ kubectl delete -f ./pod.json                      # Delete a pod using the type and name specified in pod.json

$ kubectl delete pod,service baz foo                # Delete pods and services with same names "baz" and "foo"

$ kubectl delete pods,services -l name=myLabel      # Delete pods and services with label name=myLabel

$ kubectl -n my-ns delete po,svc --all              # Delete all pods and services in namespace my-ns

**Interacting with running Pods**
$ kubectl logs my-pod                                 # dump pod logs (stdout)

$ kubectl logs my-pod -c my-container                 # dump pod container logs (stdout, multi-container case)

$ kubectl logs -f my-pod                              # stream pod logs (stdout)

$ kubectl logs -f my-pod -c my-container              # stream pod container logs (stdout, multi-container case)

$ kubectl run -i --tty busybox --image=busybox -- sh  # Run pod as interactive shell

$ kubectl attach my-pod -i                            # Attach to Running Container

$ kubectl port-forward my-pod 5000:6000               # Forward port 6000 of Pod to your to 5000 on your local machine

$ kubectl exec my-pod -- ls /                         # Run command in existing pod (1 container case)

$ kubectl exec my-pod -c my-container -- ls /         # Run command in existing pod (multi-container case)

$ kubectl top pod POD_NAME --containers               # Show metrics for a given pod and its containers


**Interacting with Nodes and Cluster**

$ kubectl cordon my-node                                                # Mark my-node as unschedulable

$ kubectl drain my-node                                                 # Drain my-node in preparation for maintenance

$ kubectl uncordon my-node                                              # Mark my-node as schedulable

$ kubectl top node my-node                                              # Show metrics for a given node

$ kubectl cluster-info                                                  # Display addresses of the master and services

$ kubectl cluster-info dump                                             # Dump current cluster state to stdout

$ kubectl cluster-info dump --output-directory=/path/to/cluster-state   # Dump current cluster state to /path/to/cluster-state

**# If a taint with that key and effect already exists, its value is replaced as specified.**
$ kubectl taint nodes foo dedicated=special-user:NoSchedule

**Resource types**
The following table includes a list of all the supported resource types and their abbreviated aliases.

_**Resource type	Abbreviated alias**_
**=============   	=================**
clusters	

componentstatuses	cs

configmaps	cm

daemonsets	ds

deployments	deploy

endpoints	ep

event	ev

horizontalpodautoscalers	hpa

ingresses	ing

jobs	

limitranges	limits

namespaces	ns

networkpolicies	

nodes	no

statefulsets	

persistentvolumeclaims	pvc

persistentvolumes	pv

pods	po

podsecuritypolicies	psp

podtemplates	

replicasets	rs

replicationcontrollers	rc

resourcequotas	quota

cronjob	

secrets	

serviceaccount	sa

services	svc

storageclasses	

thirdpartyresources	


_**Formatting output**_
-----------------
To output details to your terminal window in a specific format, you can add either the -o or -output flags to a supported kubectl command.

**Output format	**		
=============			
-o=custom-columns=<spec>	#Print a table using a comma separated list of custom columns

-o=custom-columns-file=<filename>	#Print a table using the custom columns template in the <filename> file

-o=json		#Output a JSON formatted API object

-o=jsonpath=<template>		#Print the fields defined in a jsonpath expression

-o=jsonpath-file=<filename>		#Print the fields defined by the jsonpath expression in the <filename> file

-o=name		#Print only the resource name and nothing else

-o=wide		#Output in the plain-text format with any additional information, and for pods, the node name is included

-o=yaml		#Output a YAML formatted API object


**Kubectl output verbosity and debugging**
========================
Kubectl verbosity is controlled with the -v or --v flags followed by an integer representing the log level. General Kubernetes logging conventions and the associated log levels are described here.

**Verbosity	Description**

--v=0	Generally useful for this to always be visible to a cluster operator.

--v=1	A reasonable default log level if you don’t want verbosity.

--v=2	Useful steady-state information about the service and important log messages that may correlate to significant changes in the system. This is the recommended default log level for most systems.

--v=3	Extended information about changes.

--v=4	Debug level verbosity.

--v=6	Display requested resources.

--v=7	Display HTTP request headers.

--v=8	Display HTTP request contents.

--v=9	Display HTTP request contents without truncation of contents.

***
https://github.com/ssk77/docker/files/3672498/cheatsheet-kubernetes-A4.pdf

***
**Pod Errors debug and solutions:**

**ImageInspectError**
  After addressing the root cause as found in **kubectl describe** , removed the related image of the pod.
 ** docker images**
  **docker rmi _image_id_**

**CrashLoopBackOff**
  After addressing the root cause as found in **kubectl describe** , removed the related image of the pod.
 ** docker images**
  **docker rmi _image_id_**

**Evicted**
***
