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


Description of flow marked in ⚫ (black):
*****************


This flow represents the ingress and how will the request made from the Internet, get the correct pod to respond to the request.

<b>Step 1. INTERNET:</b>  The external environment from which traffic will enter our cluster

<b> Step 2. Ingress Loadbalancer:</b> The data flow from Internet to the k8s cluster is taking place using the Ingress load balancer. When the traffic comes from the Internet to the Ingress Loadbalancer, then it creates an Ingress Object to identify the "IP Routing Tables"

<b> Step 3. IP Routing table:</b> The IPtables rules will know which Nodeport has been assigned to which pod.At the cluster level, this is the table that maps IP address range to various nodes.

<b> Step 4 and 5:</b>  The traffic will then move to the right pod through the Nodeport. 

* Ingress Controller works with "NodePort" service type of K8s

* When we use Nodeport type service, the K8s master will assign a range of network ports and the IP table rules will rule the respective traffic to the respective pod

* Ingress Object is used to expose NodePort to Internet


Description of flow marked in 🔴 (red):
*****************

This flow represents how will a pod connect to another pod in the same node.

<b> Step 1:</b>  When a pod makes a request to the IP address of another node, it makes that request through its own eth0 interface. This tunnels to the node’s respective virtual vethX interface.






