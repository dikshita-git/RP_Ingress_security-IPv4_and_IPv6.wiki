## Introduction

<b>Title: </b>

Study on Ingress filtering/securing in Kubernetes and evaluation of its best possible implementation(s) across different platforms with a focus on IPv6

----------------

<b>Goal: </b>

Ingress or incoming traffic is one of the crucial object when it comes to accessing our services externally or from outside of the cluster. In Kubernetes, Ingress can be briefly described as an API object to serve the same purpose by providing some routing rules to manage the access of the
external users to the services in the cluster typically via HTTP/HTTPS. Thus, it also becomes equally crucial to secure and filter the Ingress in order to monitor and control the traffic entering the Kubernetes cluster so that only the valid and legitimate traffic enters while the malicious and unauthorised traffic can be discarded or prevented. Though primarily, Ingress only supports one TLS port- 443 and assumes TLS termination, this project aims to study Ingress and its routing rules in a more detailed manner and how we could combine it with TLS, Let’s Encrypt etc. to secure our incoming traffic into the Kubernetes cluster(mainly using an IPV4 address). Moreover, it also focuses to analyse if the identical security measures to IPV4 addresses could be utilized in the case of IPV6 addresses as well.

----------------

<b>Approaches: </b>


|             Theoretical                     |                   Practical                             |
| ------------------------------------------- | ------------------------------------------------------- |
| <ul><li>In Kubernetes, Ingress is the object that allows access to the Kubernetes services from outside of the Kubernetes cluster.</li><li>Ingress is basically used when we have multiple services in our K8s cluster and we want the user requests to be routed to the service based on their path.</li><li> In other words, K8s Ingress is a collection of routing rules that govern how external users access the services running in a K8s cluster.</li> <li>Kubernetes Ingress is an API object that provides routing rules to manage the user's access to the services in a Kubernetes cluster typically via HTTP / HTTPS through a single externally reachable IP address.</li> <li>With Ingress, we can easily set up the rules for routing the traffic without creating a bunch of Loadbalancers or exposing each service on the node. This is the best option in production environments.</li><li>Ingresses operate at the application layer of the network stack (HTTP) and can provide features such as cookie-based session affinity and the like, which services can’t. <p>Note: Ingress is not a "service type" but is the entrypoint to the Kubernetes cluster.</p></li></ul> | <ul><li>Conceptualize Ingress as a Layer 7 Loadbalancer which is build in to the Kubernetes cluster that can be configured using the native Kubernetes primitive like any other Kubernetes object.</li><li>Now, we have to also expose the ingress so that we could access our cluster and its services from anywhere around the world.</li><li>In order to expose it, we have to either publish it as a NodePort or with a cloud-native loadbalancer. </li><li>This is just a one-time configuration and we are going to perform all our loadbalancing of SSL and URL-based routings on the Ingress Controller in near future.</li></ul> |

----------------

### 1. Ingress Networking:

Before diving deep into Ingress networking, let us rewind back to recall the kubernetes services and clusters, what are the requirements etc.

#### a) Kubernetes Service:
--------------------------------

* It is teh kubernetes resource that enables network access to the pods.
* As we know the structure of a kubernetes cluster as is shown below in the figure below:
![K8s_cluster](https://github.com/dikshita-git/RP_Ingress_security-IPv4_and_IPv6/blob/main/Page_images/RP_Readthrough/cluster_intro.PNG)
 <p align="center">Fig RP_1: Kubernetes Cluster overview (Source Courtesy: <a href="https://kubernetes.io/docs/tutorials/kubernetes-basics/create-cluster/cluster-intro/">Click here</a>)</p>

* Thus we see that a k8s cluster contains => set of nodes/node machines which run the containerized applications inside objects called as ***PODS***.
* These pods are divided based upon the type of services it provides in to various groups.
* These pods has to be able to accept a connection in some way or the other, from inside our cluster (***Internal access***) or from outside of the cluster (***External access***).
* ***Internal access*** : 
-----------------------

  * Here, each pod in the system is assigned with its own unique IP address which is called ***Pod IP***.
  * But these IP address are not static because our pods can go down any time and then new pods are created al the time in the cluster with its unique IP address. So, we cannot really rely on these IP for the internal communication as it keeps on changing every time with the pods.

* ***External access*** : 
-----------------------
  * Here, pods inside teh cluster are present inside an internal pod network and cannot be accessed by the IP address of the node.
  * But teh scenario is that the user should be able to communicate with the application from the IP address of the node.

*  Thus, as we see that both internal and external access has some disadvantage so we need something  consistent so that things inside or outside the cluster becomes accessible persistently.
*  As we know service is teh k8s object that acts as an endpoint to enable the communication between various components inside/within and outside the application.
* In other words, ***Service*** is teh stable address for the pods.
* Three important Service types in k8s:

As we know, a web-server application is typically constructed of different kinds of  pods hosting different parts of the application like the backend server, database, frontend server etc. as shown in the figure below:

![web-app_pod](https://github.com/dikshita-git/RP_Ingress_security-IPv4_and_IPv6/blob/main/Page_images/RP_Readthrough/web-app_pod.png)

<p align="center">Fig RP_2: Web application overview</p>

Fig RP_2 depicts some of the web application components and multiple pods running those components. All these pods need to communicate amongst themselves so that the web app functions as expected but as we also know that we cannot reply upon the IP address of the pods as they are never static so here comes the introduction to service types:

1. Cluster IP 
2. NodePort  
3. LoadBalancer  

----------------

### 2. Scenarios: 

##### 🟣  PART 1: <i>(WITH and WITHOUT Ingress)</i>
.....................................................

***WITHOUT INGRESS | i.e. Directly Accessing A Service By Making It A Service Of Type LoadBalancer*** 


![Without_Ingress](https://github.com/dikshita-git/RP_Ingress_security-IPv4_and_IPv6/blob/main/Page_images/RP_Readthrough/Part1_scenario_without.png)
<p align="center">Fig RP_2: Exposing our app without Ingress</p>

From the above figure, we see that if we want to expose our application "hello1-k8s.xyz" ***without Ingress***, we will then add a serviceType called "Loadbalancer" to the deployments.


***WITH INGRESS | i.e. Putting The Service Behind A Proxy That Is Externally Accessible Through A LoadBalancer***

![With_Ingress](https://github.com/dikshita-git/RP_Ingress_security-IPv4_and_IPv6/blob/main/Page_images/RP_Readthrough/Part1_scenario_with.png)
<p align="center">Fig RP_3: Exposing our app with Ingress</p>

* Well, the situation becomes different with ingress being involved. As we see in the Fig RP_3, there is a reverse-proxy layer called Ingress Controller between the Loadbalancer and Kubernetes service endpoint.
* The advantages of using Ingress comes into observation when we have multiple HTTP/HTTPS services(Eg: Each service having different URL paths or as multiple different domains) that we want to expose through a single external IP address.
* Unlike Kubernetes services, which are handled at the network layer (L3-4), ingress load balancers operate at the application layer (L5-7). Incoming connections are terminated at the load balancer so it can inspect the individual HTTP / HTTPS requests. The requests are then forwarded via separate connections from the load balancer to the chosen service backing pods. Thus as a result, network policy applied to the backing pods can restrict access to only allow connections from the load balancer, but cannot restrict access to specific original clients.
* A layer of L7 proxies can be placed before the service to apply L7 routing and policies. To achieve this, an Ingress Controller is needed.
* An Ingress Controller can be defined as a service inside the Kubernetes cluster that is configured as type LoadBalancer to receive external traffic. * The Ingress Controller uses the defined L7 routing rules and L7 policy to route traffic to the service.



##### 🟣  PART 2: <i>Use cases associated with the project</i>
..............................................................

***Scenario: 1***

We are trying to set up a Kubernetes-maintainer Nginx Ingress Controller with the help of Helm which is basically a package manager in order to manage Kubernetes. Next, we create Ingress resource in order to route the traffic from our domain hello1-k8s.xyz to our service named hello1-k8s. After this Ingress is set up, we can install the 

1. Let us have a Kubernetes cluster with 2-nodes. I have used Digital Ocean for this scenario and connected my VM to the cluster via doctl. The 2-node kubernetes cluster was created using Nodepool way:

![k8s_cluster_scenario](https://github.com/dikshita-git/RP_Ingress_security-IPv4_and_IPv6/blob/main/Page_images/RP_Readthrough/k8s_cluster_scenario.png)
<p align="center">Fig RP_4: 2-node Kubernetes cluster</p>

2. Next, let us create 2 pods on each of these nodes in the cluster:
![cluster_pods](https://github.com/dikshita-git/RP_Ingress_security-IPv4_and_IPv6/blob/main/Page_images/RP_Readthrough/k8s_cluster_pods_scenario.png)
<p align="center">Fig RP_5: 2 pods each for the 2-node Kubernetes cluster</p>

Here, * When Kubernetes creates a pod, it is run in its own isolated network using ***Network namespace*** whereas a service runs inside the pod in the pod's network. Also, the IP address allocated to this pod network is not accessible from outside the cluster.

**<u>Next, make the service in the pod accessible from outside the cluster:</u>**
* As we see from Fig RP_5, there is a layer of abstraction created by Kubernetes itself on top of multiple physical nodes or Machines.
* The physical nodes have their self network stack named as "Node Network stack" as per the image.
* Also, the pods which are created by Kubernetes creates an isolated network stack called as "Pod network stack" specially for the services that run inside the pods. These services hold an IP address each.
* A service lives inside a pod(s) and each of these pods can live on physical nodes(s).
* It is also possible that the same service can be spread across multiple pods on multiple physical node(s). 

let us assume a service is spread on 2 pods living in 2 physical nodes. In that case loadbalancing the traffic across these two pods living in 2 different nodes becomes interesting to learn about.

In such scenarios, ClusterIP comes into usage.

Kubernetes uses a layer of abstraction of ClusterIP and any traffic which is destined to the ClusterIP is load-balanced across the pods in which the service is running. Since these pods are running on different nodes of the Kubernetes cluster, thus a attachment or wiring of a ClusterIP for a service seems a feasible solution as it ensures of the fact that any traffic which is destined or sent to the ClusterIP can be sent to all the pods that are running the service to which the ClusterIP is attached to, regardless of the fact that the pods are on different physical nodes.

But there is also a problem associated with this is that, the ClusterIP is accessible only from the nodes in the kubernetes cluster. In other words, network access to the ClusterIP from outside the cluster is prohibited.

In order to make the service accessible from outside the cluster too , we have to make some explicit declarations which will allow it to be accessible outside the nodes of the cluster. This declaration is called ***Nodeport***. 

Below is a pictorial representation of the same:

![cluster_ip](https://github.com/dikshita-git/RP_Ingress_security-IPv4_and_IPv6/blob/main/Page_images/RP_Readthrough/k8s_clusterIP_scenario.png)
<p align="center">Fig RP_6: ClusterIP and Nodeport in Kubernetes cluster</p>

This from the figure above, we see that ***The Nodeport in Kubernetes wires up the NodeIP and the port with the ClusterIP.***

***It does the wiring by: *** When a NodePort is defined, it provides an IP address on the local network. Thus, any traffic which is sent to this NodePort IP and port is further routed to the ClusterIP and eventually it is load-balanced to the pods and services.

3. So in this case, when the hello1-k8s.yml file (with 3 replica pods) was created via kubectl create command, a clusterIP was also assigned to it during the service creation.
4. Next, we install the Nginx Ingress Controller to our Digital Ocean cluster using Helm.
5. Next, we expose our application using this Nginx ingress. In order to do this, we create a Ingress resource file named hello1-k8s-ingress.yml and use it to expose hello1-k8s app deployments at our domain hello1-k8s.xyz.

In this Ingress resource file, we will name our Ingress resource to be hello-k8s-ingress and mention our domain name hello1-k8s.xyz under host rule, so that hello1-k8s.xyz is routed to hello1-k8s service.

***NOTE:*** Since I am using Digital Ocean here, so I have used loadbalancer from them as well. Thus, A records for my domain was created in Digital Ocean and while creating the cluster there, an external loadbalancer was also assigned to my cluster. Hence, while adding A records to my domain, I directed them to the IP address of this loadbalancer.

A detail diagram of the working algorithm is elaborated by the image below:

![ingress](https://github.com/dikshita-git/RP_Ingress_security-IPv4_and_IPv6/blob/main/Page_images/RP_Readthrough/detail_with_ingress_scenario.png)
<p align="center">Fig RP_7: Scenario 1 Elaboration</p>

6. Once this hello1-k8s-ingress.yml file is craeted, we can check our domain and if it shows the message we have defined in our hello1-k8s.yml it means Nginx Ingress Controller is set up and running.
7. In this step, we would want to secure this ingress in our domain using cert-manager.
