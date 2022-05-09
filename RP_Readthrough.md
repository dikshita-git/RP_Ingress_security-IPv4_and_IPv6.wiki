## Introduction

<b>Title: </b>

Study on Ingress filtering/securing in Kubernetes and evaluation of its best possible implementation(s) across different platforms with a focus on IPv6

----------------

<b>Goal: </b>

Ingress or incoming traffic is one of the crucial object when it comes to accessing our services externally or from outside of the cluster. In Kubernetes, Ingress can be briefly described as an API object to serve the same purpose by providing some routing rules to manage the access of the
external users to the services in the cluster typically via HTTP/HTTPS. Thus, it also becomes equally crucial to secure and filter the Ingress in order to monitor and control the traffic entering the Kubernetes cluster so that only the valid and legitimate traffic enters while the malicious and unauthorised traffic can be discarded or prevented. Though primarily, Ingress only supports one TLS port- 443 and assumes TLS termination, this project aims to study Ingress and its routing rules in a more detailed manner and how we could combine it with TLS, Let’s Encrypt etc. to secure our incoming traffic into the Kubernetes cluster(mainly using an IPV4 address). Moreover, it also focuses to analyse if the identical security measures to IPV4 addresses could be utilized in the case of IPV6 addresses as well.

----------------

<b>Approaches: </b>


|             Theoretical                     |                   Practical                             |
| ------------------------------------------- | ------------------------------------------------------- |
|               Content Cell                  |                         Content Cell                    |
|               Content Cell                  |                         Content Cell                    |

