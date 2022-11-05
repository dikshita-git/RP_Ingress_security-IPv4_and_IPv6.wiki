## Table of Contents:

* <a href="https://github.com/dikshita-git/Research-Project/wiki/Project-Report#1-fundamentals">1. Fundamentals</a>
  
  * <a href="https://github.com/dikshita-git/Research-Project/wiki/Project-Report#11-ingress">1.1 Ingress</a>

     * <a href="https://github.com/dikshita-git/Research-Project/wiki/Project-Report#111-types-of-ingress-controllers">1.1.1 Type of ingress controllers</a>

  * <a href="">1.2 Security in kubernetes</a>

* <a href="https://github.com/dikshita-git/Research-Project/wiki/Project-Report#2-methodology">2. Methodology</a>

* <a href="https://github.com/dikshita-git/Research-Project/wiki/Project-Report#3-results">3. Results</a>

* <a href="https://github.com/dikshita-git/Research-Project/wiki/Project-Report#4-summary">4. Summary</a>




----------------------------------------------------

## 1. Fundamentals

#### 1.1 Ingress:


Ingress is the object that allows access to the Kubernetes services from outside of the Kubernetes cluster. It is basically used when we have multiple services in our K8s cluster and we want the user requests to be routed to the service based on their path. In other words, K8s ingress is a amalgamation of routing rules that control how the external users can/should access the services running in a K8s cluster typically via HTTP/HTTPS (operate at the application layer of the network stack) through a single externally reachable IP address. The figure below depicts the two main components of an ingress which play a crucial role in its implementation in a cluster.

<kbd>![ingress_components](https://github.com/dikshita-git/Research-Project/raw/main/Wiki-page-images/Others/Ingress_new_components.png)</kbd>
<p align="center"><i>Fig: Ingress components</i></p>

#### A) Ingress controllers

1) They are similar to pods just like any other applications. Hence they are part of cluster and can see other pods too.

2) Ingress resources require an Ingress Controller component to run as a Layer 7 proxy service inside the cluster.

3) Once we have deployed the pod for the Ingress Controller, the Kubernetes rule says that the pod cannot be directly exposed. It has to have a service. This implies that we have an ***"Ingress service"*** created which is basically a ***"NodePort"*** so that the services can be accessed by the outside world.
A service should be a ClusterIP so that the services cannot be accessed directly but only be accessed via the Ingress.
Hence, in the Fig Ingress_2 we define the services as ClusterIP(means they cannot be accessed from outside of the Internet) but since the Ingress Controller can access these services and Ingress Controller itself is exposed, thus we get to see or access the services.
Once the Ingress Controller is created, we have to define the rules separately as they are not defined inside the Ingress Controller .

4) The controller has the ability to inspect HTTP requests and thus directs a client to the correct pod based on URL path or domain name it finds.

<kbd>![ingress_rule_eg](https://github.com/dikshita-git/Research-Project/raw/main/Wiki-page-images/Others/New_Ingress_working_principle.png)</kbd>
<p align="center"><i>Fig: Working principle of ingress</i></p>

In the picture above,

  i. An User sends or visits an URL in the browser, that gets redirected to the Ingress Service

  ii. Ingress Service then forwards the request to Ingress Controller

  iii. Ingress Controller then checks the Ingress rules and based on these rules, it takes a decision to.


<kbd>![ingress_service](https://github.com/dikshita-git/Research-Project/raw/main/Wiki-page-images/Others/Ingress_intro.png)</kbd>
<p align="center"><i>Fig: Exposing multiple services using ingress</i></p>

In the figure above,

   i. There is only one entrypoint in ingress(2nd block) that all traffic goes through.

   ii. Each service is connected to 1 ingress controller, which in turn is connected to many internal pods.


#### B) Ingress API object

This API object is meant to define the routes and mapping to the external traffic in order to access the services inside the cluster. It also provide SSL termination, loadbalancing and <a href="">name-based virtual hostingy</a>.

##### Name-based virtual hosting:

It is a method to host multiple domain names in a single or a collection of servers and uses the host name given by the client. This host name is given by the protocol which is used. Name-based virtual hosting thus also involves an advantage of saving IP addresses.


#### 1.1.1 Types of ingress controllers:



#### 1.2 Security in kubernetes:


## 2. Methodology



## 3. Results


## 4. Summary
