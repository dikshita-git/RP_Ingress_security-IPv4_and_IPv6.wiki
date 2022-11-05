## Table of Contents:

* <a href="https://github.com/dikshita-git/Research-Project/wiki/Project-Report#1-fundamentals">1. Fundamentals</a>

* <a href="https://github.com/dikshita-git/Research-Project/wiki/Project-Report#2-methodology">2. Methodology</a>

* <a href="https://github.com/dikshita-git/Research-Project/wiki/Project-Report#3-results">3. Results</a>

* <a href="https://github.com/dikshita-git/Research-Project/wiki/Project-Report#4-summary">4. Summary</a>




----------------------------------------------------

## 1. Fundamentals

Ingress is the object that allows access to the Kubernetes services from outside of the Kubernetes cluster. It is basically used when we have multiple services in our K8s cluster and we want the user requests to be routed to the service based on their path. In other words, K8s ingress is a amalgamation of routing rules that control how the external users can/should access the services running in a K8s cluster typically via HTTP/HTTPS (operate at the application layer of the network stack) through a single externally reachable IP address. The figure below depicts the two main components of an ingress which play a crucial role in its implementation in a cluster.

![ingress_components](https://github.com/dikshita-git/Research-Project/raw/main/Wiki-page-images/Others/Ingress_new_components.png) 
<p align="center">Fig: Ingress components</p>

Ingress controllers are ----> pods just like any other applications. so they are part of cluster and can see other pods too.
Ingress resources require an Ingress Controller component to run as a Layer 7 proxy service inside the cluster.




## 2. Methodology



## 3. Results


## 4. Summary
