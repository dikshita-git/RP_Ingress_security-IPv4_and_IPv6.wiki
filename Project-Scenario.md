## 🟣 IP Details:
---------------------

* Given IP Range (Short form): <u>2001:638:408:200:e000::/68 </u>

* Given IP Range (Long form) : <u>2001:0638:0408:0200:e000:0000:0000:0000/68 </u>

* Address Range Plan:   

|Serial No:   | Range Plan	         |         K8s Component             | Description    |
|-------------|--------------------------|---------------------------------|------------------|
|      1      |  2001:0638:0408:0200:e100:0000:0000:0000  |    Master Node     |    Main address of the master node    |
|      2      |(2001:638:408:200:e000::/104 - 2001:638:408:200:efff:ffff:ff00:0/104)|   Node CIDR     | <ul><li>Range used to allocate subnets to Nodes.</li><li> Maximum difference in Kubernates between Node range and block size (below) is 16 (Calico allows any size).</li>  </ul>   |
|      3      |(2001:638:408:200:e000::/120 - 2001:638:408:200:efff:ffff:ffff:ff00/120)   |  For each node  |  <ul><li>Allocating a /120 CIDR from the Node CIDR range to each node; each Pod gets an address from the range.</li><li> This allows 65,000 Nodes, with 250 Pods on each. </li><li>Calico block range is 116-128 with default /122 for 64 Pods per Node (Kubernetes allows larger subnets).</li>  </ul>    |
|      4      | (2001:0638:0408:0200:e000::/112 - 2001:638:408:200:efff:ffff:ffff:0/112)  |   Service CIDR   | <ul><li>Range allocated for Services, /112 allows 65,000 Services.</li> <li>Maximum size in Kubernetes is /108</li></ul> |



## 🟣 RP K8s Scenario:
-----------------------


<p align="center"><img src="https://github.com/dikshita-git/RP_Ingress_security-IPv4_and_IPv6/blob/main/Page_images/My_Scenario/corrected_Scenario.png" width: 800px; height:800px;></p>

<p align="center">Fig: Scenario based Kubernetes Model</p>


### <u>Description of flow marked in ⚫ (black):</u>


This flow represents the ingress and how will the request made from the Internet, get the correct pod to respond to the request.


<b><i>1. Eth0: </i></b>

Eht0" is a virtual ethernet device and a tunnel which connects the pod's network with the node on the pod's side.

Whilst each pod thinks it has a normal ethernet device called "Eth0" to make the network requests through but in real kubernetes is faking it as it i s just a virtual ethernet connection.

In other words, each pod's eth0 device is actually connected to a virtual ethernet device in the node.


<b><i>2. VethX: </i></b>

The same eth0 device is renamed as "VethX" (Why the X? There’s a vethX connection for every pod on the node. So they’d be veth1, veth2, veth3, etc.) in the node's side.


<b><i>3. IPTABLES: </i></b> 

* In iptables mode, kube-proxy creates iptables rules for kubernetes services which ensure that the request to the service gets routed (and load balanced) to the appropriate pods.

As long as these iptables rules exist, requests to services will get routed to the appropriate pods even if kube-proxy process dies on the node. Endpoints for new services won’t work from this node, however, since kube-proxy process won’t create the iptables rules for it.

* In this mode, kube-proxy watches for changes in the API Server. For each new Service, it installs iptables rules, which capture traffic to the Service's clusterIP and port, then redirects traffic to the backend Pod for the Service. 

* The Pod is selected randomly. 

* Traffic packages have to be filtered by iptables, which uses the rules defined in the node by kube-proxy. 


<b><i>4. IPVS: </i></b> 

Kube-proxy in IPVS mode redirects traffic with lower latency, higher throughput, and better performance than kube-proxy in iptables mode.


<b><i>IPVS vs. IPTABLES: </i></b>

* IPVS provides better scalability and performance for large clusters.

* IPVS supports more sophisticated load balancing algorithms than IPTABLES (least load, least connections, locality, weighted, etc.).

* IPVS supports server health checking and connection retries, etc.


<b><i>5. Kube-proxy:</i></b>

The Kubernetes network proxy (aka kube-proxy) is a daemon running on each node. It basically reflects the services defined in the cluster and manages the rules to load-balance requests to a service's backend pods.


### <u>Description of flow marked in 🔴 (red):</u>


This flow represents how will a pod connect to another pod in the same node.

If one Pod wants to send data / connect to another Pod,

1. First, it will connect using Pod-1’s interface (eth0) to root network namespace’s virtual interface-0 (veth0).

(From the Root Network Namespace, root interface (eth0) will create a virtual interface (veth0, veth1,.) for every Pods and which is assigned to 
each Pod network namespace. Then, every Virtual interface will connect through the virtual bridge which will send and receive data using [ARP] 
(https://en.wikipedia.org/wiki/Address_Resolution_Protocol) protocol.)

2. Then, Root Network Namespace’s virtual interface-0 (veth0) will connect to the virtual bridge (vbr0).

3. Next, data will send from vbr0 to virtual interface-1 (veth1).

4. Finally, data will be sent from veth1 to eth0 of pod-2’s Network Namespace.



### <u>Description of pod-to-pod networking in different nodes:</u>


1. Firstly, when the network bridge br0 asks the pods if they have the right IP address, then this time "none" of them will say "YES".

2. Then this bridge will fall back to the default gateway. This goes upto the cluster level and looks for the IP address.

3. At the cluster level, there is a table that maps IP address range to various nodes.

4. Pods on these nodes have been assigned IP address from those ranges.

5. ***Eg:***

    Kubernetes might give pods on Node 1 addresses like 100.96.1.1, 100.96.1.2, etc.

    Kubernetes gives pods on node 2 addresses like 100.96.2.1, 100.96.2.2, and so on.

    Then this table will store the fact that IP addresses that look like 100.96.1.xxx should go to node 1, and addresses like 100.96.2.xxx need to go to 
    node 2.

6. After we’ve figured out which node to send the request to, the process proceeds the roughly same as if the pods had been on the same node all along.



### <u>Discovering Services: </u>


There are two ways Kubernetes discovers a Service:

***1. Environment Variables:*** 

* The kubelet service running on the node where your Pod runs is responsible for setting up environment variables for each active service. 


***2. DNS:*** 

* The DNS service is implemented as a Kubernetes service that maps to one or more DNS server Pods, which are scheduled just like any other Pod. 

* Pods in the cluster are configured to use the DNS service, with a DNS search list that includes the Pod's own namespace and the cluster's default domain. 

* A cluster-aware DNS server, such as CoreDNS, watches the Kubernetes API for new Services and creates a set of DNS records for each one. If DNS is enabled throughout your cluster, all Pods can automatically resolve Services by their DNS name. 

* The Kubernetes DNS server is the only way to access ExternalName Services.