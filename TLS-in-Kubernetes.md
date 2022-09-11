## Securing Applications running in Kubernetes

Though Kubernetes can be considered to be the most useful orchestration tool in today's world, but to secure the applications running inside it is also a crucial topic to be thought about. Exposing an application to Internet brings multiple ways of cyber threats and compromises thereafter affecting our application running.

This implies to putting us with 3 particular questions to answer!

1. How to expose the applications or K8s services outside the cluster "securely"?
2. How could we get a certificate for our running application/services?
3. How to secure the entire Kubernetes cluster?

Well, the common solution for all the above questions is ***TLS***. 

### TLS:
