## What is it?
-----------------

1. K8s is a system for running and co-ordinating the containerized applications across a cluster of machines
2. It is a portable, extensible, open-source platform designed to completely manage the workloads, lifecycle of containerized applications and services using methods that provide portability, scalability and high-availability(HA).
3. In K8s, users can define how our applications ***should run*** and ***the ways they should be able to interact with other applications or outside world***.


## Usages
----------

1. Scale our services up or down
2. Perform graceful rolling updates
3. Switch the traffic between different versions of our applications to test the features or rollback the problematic deployments. This process is called ***CANARY DEPLOYMENTS***


## K8s Architecture
-------------------

K8s is mainly composed of:

| Master Node   | Worker Node(s) |
| ------------- | -------------  |
| It hosts the K8s Control Plane that controls and manages the whole K8s system  | Worker nodes run the actual application we deploy  |

![](https://github.com/dikshita-git/RP_Ingress_security-IPv4_and_IPv6/blob/main/Page_images/K8s_components.PNG)
Source courtesy: <a href="">Kubernetes in Action by Luksa, Marko</a>






