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



## 🟣 K8s Network Model Scenario:
---------------------------------


<p align="center"><img src="https://github.com/dikshita-git/RP_Ingress_security-IPv4_and_IPv6/blob/main/Page_images/My_Scenario/Scenario.png" width: 800px; height:800px;></p>

<p align="center">Fig: Scenario based Kubernetes Model</p>









