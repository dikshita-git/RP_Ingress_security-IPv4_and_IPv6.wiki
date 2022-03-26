----------------------
## <u>Introduction</u>


1. In Kubernetes, Ingress is the object that allows access to the Kubernetes services from outside of the Kubernetes cluster.
2. Kubernetes Ingress is an API object that provides routing rules to manage the user's access to the services in a Kubernetes cluster typically via HTTP/HTTPS through a single externally reachable IP address.
3. With Ingress, we can easily set up the rules for routing the traffic without creating a bunch of Loadbalancers or exposing each service on the node. This is the best option in production environments.
4. Ingresses operate at the application layer of the network stack (HTTP) and can provide features such as cookie-based session affinity and the like, which services can’t


------------------------
## <u>Components</u>

![Ingress_components](https://github.com/dikshita-git/RP_Ingress_security-IPv4_and_IPv6/blob/main/Page_images/Ingress_new_components.png)
<p align="center"><b>Fig Ingress_1:</b> Components of Ingress</p>


| Ingress API Object  | Ingress Controller |
| ------------------- | ------------------ |
|  <ul><li>The API object indicates the services that need to be exposed outside the cluster. It consists of the routing rules.</li></ul>                  |  <ul><li>Ingress Controllers are ----> pods just like any other applications. so they are part of cluster and can see other pods too.</li><li> Ingress resources require an Ingress Controller component to run as a Layer 7 proxy service inside the cluster.</li><li>To make the Ingress resource work, an Ingress Controller is needed to be running in the Kubernetes cluster.</li></ul>                  |



------------------------
## <u>Working Principle</u>

![Ingress_intro](https://github.com/dikshita-git/RP_Ingress_security-IPv4_and_IPv6/blob/main/Page_images/Ingress_intro.png)
<p align="center"><b>Fig Ingress_2:</b> Exposing multiple services via Ingress</p>

1. Being inside the cluster themselves, Ingress Controllers like other Kubernetes pods have to be exposed to the outside via a service with a type of either ***NodePort*** or ***Loadbalancer***.
2. In the Fig Ingress_2, <p>There is only one Entrypoint in Ingress(2nd block) that all traffic goes through.</p><p>Each service is connected to 1 Ingress Controller, which in turn is connected to many internal pods.</p><p>The controller has the ability to inspect HTTP requests and thus directs a client to the correct pod based on URL path or domain name it finds.</p>


------------------------
## <u>Why is it needed?</u>

1. One important reason is that each ***LoadBalancer*** service requires its own load balancer with its own public IP address, whereas an ***Ingress*** only requires one, even when providing access to dozens of services. 

In other words:

![Ingress_intro_simple](https://github.com/dikshita-git/RP_Ingress_security-IPv4_and_IPv6/blob/main/Page_images/Ingress_intro_simple.png)
<p align="center"><b>Fig Ingress_3:</b> Ingress in Detail</p>
