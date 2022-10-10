
1. In K8s, the pods where our applications live are so temporary that they get a new IP address every time they are launched. This is because the pods are destroyed dynamically and recreated with each deployment.
2. Thus, with this process we will lose the track of the dynamically changing IP address of the pods all the time.
3. Hence, we need some technique in which we could refer to it instead of depending on to track their IP address which is changing all the time. Hence, ***Service*** came into play.
4. Service is a layer of abstraction or isolation that maps to one or more pods. This abstraction will allow other applications or pods to reach the service by simply referring to the "Service name".
<p>Which also means that there is no more dependency on knowing the IP address assigned to the pods anymore. External application and end-users can also access the services given the fact they are exposed publicly to the Internet. </p> 

In order to understand Ingress Controller and the operational differences between its types, we have to first get along with Ingress and Ingress Controllers: why do we need them and how do they align to support each other in the kubernetes cluster.

Let us consider an application named <b>"App"</b> deployed on Kubernetes cluster with 2 number of replicas which run on 2 different Worker nodes inside the cluster as shown below:

<img src="https://github.com/dikshita-git/RP_Ingress_security-IPv4_and_IPv6/blob/main/Wiki-page-images/Research_Question/1.%20Ingress/1.drawio.png" width=500>

Now, in order to make our App accessible publicly, we have to create a Service of type Nodeport. Whenever we try to create a service for our application and if the IP address of atleast one of the  worker nodes and port number which is defined as part of the service is known, we can easily access our application from outside. This kind of service is referred to as 🔎 <b>External service<sup>1</sup></b> i.e. we can access our application outside the kubernetes cluster. Once this service receives the request from multiple clients, it will do the 🔎 <b>loadbalancing<sup>2</sup></b> and forwards the request to the application pods running on the 2 worker nodes.
Whenever we define our service with ***-type=NodePort*** , that particular service will be created as ***External Service***.

🟢 It is ***good*** for Development and Testing. 🔴 But not for Production application because there might be high chances that on eof our nodes might be crashed or the complete Kubernetes cluster might crash. In that case, the IP address of nodes and port number might change and additionally, we also do not want to share teh IP address  of worker nodes and port numbers to the clients. Thus, here again we have to create an 🔎 <b>Internal service</b>.

In order to create Internal service, we need to :

1. Define the service type as ***ClusterIP***.
2. This is available only inside the kubernetes cluster and the applications inside that kubernetes cluster can only access our service.
3. This means, it is 🔴not ***public***.
4. Also, it is to be kept in mind that providing the access to the service directly to the client is not recommended due to security reasons.


💡<b>NOTE:</b> 🔦
>In order to make our services secure, we can create service as an ***Internal service*** by defining type as ***ClusterIP***  so that teh service is not accessible outside the cluster.
>Once we create service as ***Internal service***, then our clients cannot access our service using IP address and port number.

The goal to provide our our clients the access to our application in a secured way is where the term ***Ingress*** comes into the play.

In Kubernetes terminology, we call it as an ***Ingress Resource/Ingress Rule***. We can create an INgress Resource by defining an YAML file siilar to defining a service. Here is an overview of content of Ingress YAML file: <a href="https://github.com/dikshita-git/RP_Ingress_security-IPv4_and_IPv6/blob/main/K3s/Certificate_with_k3s%2Btraefik/ingress.yaml"><code>Ingress</code></a>.
We define:

* ***"kind"*** as Ingress and 
*Iimportant part is under ***"specs"*** or ***specifications*** where we define the set of routing rules with 
 * ***host*** as - Domain name. This using this domain name, the clients can access the application. Domain name is assigned to the ***hsot*** attribute and 
 
Ingress resource alone cannot do all these job and needs an ***Ingress Controller*** which is basically an incrementation of teh Ingress resource. Ingress controller can be simply defined as a pod which is running on one of the worker nodes in our kubernetes cluster. We caan define the iNgress Controller as a ***Daemon set*** or ***Deployment***. If the ingress controller is defined as:

| Daemon Set    | Deployment    |
| ------------- | ------------- |
|<ul><li>A DaemonSet ensures that all (or some) Nodes run a copy of a Pod.</li> <li>A DaemonSet schedules exactly one type of Pod per cluster node, masters included, thus when the ingress controller is defined using DaemonSet, the controllers are created on each worker node.</li> <p>Eg: If we have 6 worker nodes fro our application, then Ingress controller will be created on 6 worker nodes.</p></ul>   | <ul><li>In a reasonably large cluster deploying ingress as deployment with multiple replicas is suitable compared to daemonset.</li><li></li>Sometimes if the ingress-controller is running via a deployment and one of the nodes didn't have the pod allocated then the node could be listed as "unhealthy" in the loadbalancer targergroup healthcheck. </ul>  |


--------------------------
## <u>Types of K8s Service</u>

| Cluster IP   |     NodePort     |    LoadBalancer    |    ExternalName     |     DNS     |
| -----------  | ---------------- |------------------- |-------------------- |------------ |
|  <ul><li>Accessible <u>within the cluster</u>.</li><li>Here, dependent applications can interact with other applications internally using the Cluster IP service.</li><li><b>YAML file of Cluster IP: </b>![cluster_ip](https://github.com/dikshita-git/RP_Ingress_security-IPv4_and_IPv6/blob/main/Page_images/cluster_ip.PNG)<p>Source courtesy: <a href="https://www.densify.com/kubernetes-autoscaling/kubernetes-service-load-balancer">Click here</a></p></li></ul>   |   <ul><li>NodePort services are accessible <u>outside the cluster</u>.</li><li>It does so by creating a  mapping of ***pods*** with the ***hosting node/machine*** on a static port.</li><li><b>Eg:</b>If we have a node with IP address ---> 10.0.0.20 and a Redis pod running under it. <p>Then NodePort will expose <b>10.0.0.20:30038 (assuming the port number to be 30038)</b>, which we can access outside the K8s cluster.</p></li><li><b>YAML file of NodePort:</b>![nodeport](https://github.com/dikshita-git/RP_Ingress_security-IPv4_and_IPv6/blob/main/Page_images/nodeport.PNG) <p>Source courtesy: <a href="https://www.densify.com/kubernetes-autoscaling/kubernetes-service-load-balancer">Click here</a></p></li></ul>  |  <ul><li>This service type creates Loadbalancers in various Cloud providers like GCP, Azure, AWS etc. to expose our application to the Internet.</li><li>The Cloud provider then provides a mechanism for routing the traffic to the services.</li><li>This service type is most commonly used in web application or website.</li><li><b>YAML file of Loadbalancer service type</b>![loadbalancer](https://github.com/dikshita-git/RP_Ingress_security-IPv4_and_IPv6/blob/main/Page_images/loadbalancer.PNG)<p>Source courtesy: <a href="https://www.densify.com/kubernetes-autoscaling/kubernetes-service-load-balancer">Click here</a></p></li></ul>  | <ul><li>For any pod to access an application outside the K8s cluster like the external DB server, we have to use the ***ExternalName*** service type.</li><li>Here, instead of endpoint object (like we saw in rest of the service type under section <b>"spec"</b>), the service will simply redirect to a CNAME of the external server.</li><li><b>YAML file of Externalname service type</b>![external_name](https://github.com/dikshita-git/RP_Ingress_security-IPv4_and_IPv6/blob/main/Page_images/external_name.PNG)<p>Source courtesy: <a href="https://www.densify.com/kubernetes-autoscaling/kubernetes-service-load-balancer">Click here</a></p></li></ul>  |




------------------------------
## <u>Introduction to Ingress</u>


1. In Kubernetes, Ingress is the object that allows access to the Kubernetes services from outside of the Kubernetes cluster.
2. Ingress is basically used when we have multiple services in our K8s cluster and we want the user requests to be routed to the service based on their path.
3. In other words, K8s Ingress is a collection of routing rules that govern how external users access the services running in a K8s cluster.
4. Kubernetes Ingress is an API object that provides routing rules to manage the user's access to the services in a Kubernetes cluster typically via HTTP/HTTPS through a single externally reachable IP address.
5. With Ingress, we can easily set up the rules for routing the traffic without creating a bunch of Loadbalancers or exposing each service on the node. This is the best option in production environments.
6. Ingresses operate at the application layer of the network stack (HTTP) and can provide features such as cookie-based session affinity and the like, which services can’t.
7. ***Eg:*** Let us have a Kubernetes cluster where we have a pod named "myapp pod" (which is my application) and "myapp service" which is its corresponding service.

Now, the first thing we need in an UI application is -----> to be accessible through browser. Thus for external request to be able to reach our application. For this, we have 2 ways:

    <ul>
       <li><u>Way 1(Easiest):</u> Using ***External service*** where we can basically access the application using HTTP protocol, the IP address of the Node and the port number. However, this is feasible and better for test cases as it will render the final product somewhat like: ***http://IP_address_of_Node:Port_number***.<p>But we want our final product to be like: ***https://domain_name***.</p> <p>This is where the Kubernetes component called "Ingress" comes in to picture.</p></li>
       <li><u>Way 2:</u> So now, we will have a "myapp ingress" and instead of "External Service" we will have now an "Internal Service".<p>Hence, now we would not open our application through the IP address and the port number but rather by the domain name of the application.</p><p>Now, if the requests come from the browser, it will first reach the "Ingress" and Ingress will then redirect it to the Internal service and eventually it will end up with the pod.</p> </li>
   </ul>

------------------------------------
<b>EXTERNAL SERVICE vs INGRESS</b>

| EXTERNAL SERVICE    |       INGRESS      |
| ------------------- | ------------------ |
|                     |                    |
|  <p align="center"><img src="https://github.com/dikshita-git/RP_Ingress_security-IPv4_and_IPv6/blob/main/Page_images/Ingress_external_service.png" width=300px;><p><b>Source:</b> <a href="https://kubernetes.io/docs/concepts/services-networking/service/">Click here</a></p></p><ul><li>This is a service of type "Loadbalancer" which means we are opening it to public by assigning an external IP address to the service </li><li></li><li></li></ul>               |                    |


------------------------
## <u>Components</u>

![Ingress_components](https://github.com/dikshita-git/RP_Ingress_security-IPv4_and_IPv6/blob/main/Page_images/Ingress_new_components.png)
<p align="center"><b>Fig Ingress_1:</b> Components of Ingress</p>


| Ingress API Object  | Ingress Controller |
| ------------------- | ------------------ |
|  <ul><li>The API object indicates the services that need to be exposed outside the cluster. It consists of the routing rules.</li></ul>                  |  <ul><li>Ingress Controllers are ----> pods just like any other applications. so they are part of cluster and can see other pods too.</li><li> Ingress resources require an Ingress Controller component to run as a Layer 7 proxy service inside the cluster.</li><li>To make the Ingress resource work, an Ingress Controller is needed to be running in the Kubernetes cluster.</li></ul>                  |



------------------------
## <u>Working Principle</u>

![Ingress_working_principle](https://github.com/dikshita-git/RP_Ingress_security-IPv4_and_IPv6/blob/main/Page_images/New_Ingress_working_principle.png)
<p align="center"><b>Fig Ingress_2:</b> Working Principle of Ingress</p>

<ul>    
<li> Ingress can be described like a pod that we deploy in our cluster.</li>
<li> Ingress Controller is a software that has to be installed.</li>
<li> Once we have deployed the pod for the Ingress Controller, the Kubernetes rule says that the pod cannot be directly exposed. It has to have a 
service. </li>
Thus, we have an ***"Ingress service"*** created which is basically a ***NodePort*** so that the services can be accessed by the outside world.
<li>Earlier, we directly accessed the services. But when we are working with Ingress, the rule says that ***A service should be a ClusterIP so that 
the services cannot be accessed directly but only be accessed via the Ingress.</li>
Hence, in the Fig Ingress_2 we define the services as ClusterIP(means they cannot be accessed from outside of the Internet) but since the Ingress 
Controller can access these services and Ingress Controller itself is exposed, thus we get to see or access the services.
<li>Once the Ingress Controller is created, we have to define the rules separately as they are not defined inside the Ingress Controller .</li>
<li> Hence in the Fig Ingress_2, </li>
             
    1. The User sends or visits an URL in the browser, that gets redirected to the Ingress Service
    2. Ingress Service then forwards the request to Ingress Controller
    3. Ingress Controller then checks the Ingress rules and based on these rules, it takes a decision to where the request has to be sent to.
         
       If rule says to go to example.com/video service then it goes there otherwise if it says to go to example.com/image, it goes there
    4. These services in the Fig Ingress_2 act as LoadBalancers to the Pods(Pod replica 1,2,3...).

Thus our requests' response is sent **from the Pod** **through the service**, **through the Ingress Controller**, **through the Ingress service** and reaches back to us.

<li>Being inside the cluster themselves, Ingress Controllers like other Kubernetes pods have to be exposed to the outside via a service with a type of either **NodePort** or **Loadbalancer**.</li>

![Ingress_intro](https://github.com/dikshita-git/RP_Ingress_security-IPv4_and_IPv6/blob/main/Page_images/Ingress_intro.png)
<p align="center"><b>Fig Ingress_2:</b> Exposing multiple services via Ingress</p>

<li>In the Fig Ingress_2, <p>There is only one Entrypoint in Ingress(2nd block) that all traffic goes through.</p><p>Each service is connected to 1 Ingress Controller, which in turn is connected to many internal pods.</p><p>The controller has the ability to inspect HTTP requests and thus directs a client to the correct pod based on URL path or domain name it finds.</p></li>
</ul>

------------------------
## <u>Why is it needed?</u>

1. One important reason is that each ***LoadBalancer*** service requires its own load balancer with its own public IP address, whereas an ***Ingress*** only requires one, even when providing access to dozens of services. 

In other words:

![Ingress_intro_simple](https://github.com/dikshita-git/RP_Ingress_security-IPv4_and_IPv6/blob/main/Page_images/Ingress_intro_simple.png)
<p align="center"><b>Fig Ingress_3:</b> Ingress in Detail</p>

-------------------------

## <u>Path-based routing</u>

One of the most important necessities of ingress controllers is that it supports both <a href="https://github.com/dikshita-git/RP_Ingress_security-IPv4_and_IPv6/blob/main/K3s/Chapters/Results/5.1_Basic_properties_of_underlying_implementations.md#path-based-routing">Path-based</a> and <a href="">Host-based loadbalancing </a> and SSL termination. In this project, mostly host-based loadbalancing is used. Moreover, the L7 laodbalancing supports only HTTP and HTTPS rules for directing the trafiic and hence they listen on port numbers 80 and 443 respectively.

#### Path-based routing:

* No host is specified here. Thus, the rule is applicable to all the inbound HTTP(S) traffic through the ingress controller.
* <code>PathType</code> field is required and specifies one of the three possible ways of interpretation of ingress object path mainly: ***"Exact"*** , ***"Prefix"***.
  
* <code>Exact</code> - matches the URL path exactly and with case sensitivity.
  
* <code>Prefix</code> - here the matches are based on a URL path prefix split by /. Moreover, the matches are case-sensitive too liek in Exact type and is done on path element-by-element basis.

The figure below explains Path-based routing in ingress in details:

<img src="https://github.com/dikshita-git/RP_Ingress_security-IPv4_and_IPv6/blob/main/Wiki-page-images/Research_Question/1.%20Ingress/Path-based_routing.drawio.png" width= 800>