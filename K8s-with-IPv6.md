### Introduction to Dual-Stack k8s
------------------------------------

The name itself suggests that we have dual-stack or in other terms we can use either of the protocols IPv4 or IPv6. This also infers that we can assign both our IPv4 and IPV6 address to the kubernetes pods and other resources at the same time. Though, the implementation of IPv6 makes the scenario a bit more complex than using IPv4 addresses but it also enables us to save many IPv4 address as they are relatively very narrow and we  could assign many unique public IPs which again infers that each pod in kubernetes can have its own internet-facing address which was not possible with IPv4a addresses.

This advantage comes with a big security responsibility as well since we will have an extra risk factor associated with public IP address which are exposed to internet. Thus the implementation of Kubernetes with IPv6 requires a very tight layer of security.

Enabling this security further also implies that we are securing our Kubernetes as well and saving it from the hackers.

IPv6 in Kubernetes also complicates the Load-balancing because the admins will have to ensure that external resources do not bypass the loadbalancers or ingress controllers by sending the requests directly to the IPv6 address of the Kubernetes Pods instead of teh controller that is assigned to manage teh traffic to it.

Here again, Kubernetes Ipv6 implementation makes the Kubernetes IoT friendly.

-----------------------------------------

### Prerequisites to enable ipv6 
------------------------------------

1. 

