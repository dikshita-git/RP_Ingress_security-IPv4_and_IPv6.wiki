## Rules of Kubernetes Basic Model


1. Every pod gets its own IP address.
2. NAT is not required to connect containers in a pod or multiple pods in a node.
3. Agents like system daemon, kubelet get all-access passes
4. Shared namespaces(IP, MAC address)



**********************



## Kubernetes Networking involves


### 1. <u>Container-Container Networking: </u>


<p align="center"><img src="https://github.com/dikshita-git/RP_Ingress_security-IPv4_and_IPv6/blob/main/Page_images/C-2-C-networking.drawio.png"></p>

<p align="center">Fig: Container to container networking</p>



1. Container-to-container networking happens through the pod network namespace. This allows two containers in a same pod to communicate each other via ***Localhost*** and ***Port number***.

   Containers in the same pod are in the same network namespace. That is why communication between containers is possible via localhost while port 
   numbers need to be taken care of in case of multiple containers in the same pod.

***a) Network namespace:***

- Collection of network interfaces (connection between two pieces of the equipment on a network)and routing tables (instruction from where to send the network packets)
- Namespaces are helpful as we can have many network namespaces on the same VM without interference
- Each pod get its own namespace.

   
<b>***NOTE***</b> 💡 

***There is a secret container called <b>PAUSE CONTAINER</b> that runs on every pod in K8s.***

***The 1st job of this container is to keep namespace open if all the other containers in the pod die.***


2. Network namespace allows us to have a separate network interface and routing tables that are isolated from the rest of the system and operate independently.





### 2. <u>Pod-Pod Networking: </u>