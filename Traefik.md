### Introduction
--------------------

1. An open-source and cloud-native Edge Router, HTTP reverse-proxy and load-balancer for HTTP and TCP that is very easily integrated with Docker, Kubernetes, Lets Encrypt etc.
2. It is very easy to integrate with Docker and Lets Encrypt and much more features
3. It has automatic TLS
4. Supports Auto-Service Discovery
5. Supports HTTP2, WebSockets
6. High Availability(HA) mode is available


***
### Working Principle
------------------------
![](https://github.com/dikshita-git/RP_Ingress_security-IPv4_and_IPv6/blob/main/Page_images/Traefik_working.PNG)

Traefik has 4 fundamental concepts:


_**1. ENTRYPOINTS:**_

a) Entrypoints are the network entry points into Traefik and are the ports where Traefik listens for traffic. 

b) They can be defined using:

      *A port: 80, 443,….

      *SSL (Certificates, keys, authentication with a client certificate signed by a trusted CA)

      *Redirection to another entrypoint. _**Eg:**_ redirection from HTTP--->HTTPS


_**2. ROUTERS:**_

a) They are the ones who listen to entrypoints and match domains and paths to services.

b) A route has a rule, which defines the route, a service and a set of middleware.


_**3.MIDDLEWARE:**_

a) They run in between Router and Service

b) They can modify the request and response.

c) Traefik has useful middlwares for adding headers, redirecting, rate limiting etc.


_**4. SERVICES:**_

a) They are our applications to where traffic should be routed.

b) A service may be a single container or  a multi-container in a load-balancing set-up.

c) Eg: of services: HTTP, UDP or TCP


***
### Why do we need Traefik?
----------------------------

1. It makes deployment of microservices easier.

2. Traefik integrates with our existing infrastructure components and configures itself automatically and dynamically.

3. Traefik comes with a powerful set of middlewares that enhances its capabilities to include Load-balancing, API Gateway, orchestrator Ingress, east-west service communications and more.

_**Let us take an example:**_

![](https://github.com/dikshita-git/RP_Ingress_security-IPv4_and_IPv6/blob/main/Page_images/traefik_eg.jpg)

Let us have a Node.js application (with a database) and let it have multiple versions running on multiple ports(1111,1112,1113....).

Here, **Without any proxy/reverse-proxy integration:** Here the Clients are forced to make a GET request to the Node.js application directly and optionally to the DB whenever there is no cache.

Now, lets insert a Reverse proxy in this example. We are using Traefik in this case and then it looks like:



***
### TLS and Traefik
----------------------------------------

1. Traefik supports TLS both with manually defined keys and through Lets Encrypt

2. When using Lets Encrypt: Traefik will automatically renew certificates when needed and automatically provision them when new services are added

3. Traefik supports HTTP and DNS challenges although more configuration might be needed for DNS

4. Traefik stores their certificates in custom JSON format rather than storing it in .crt and .key format


***
### Use cases of Traefik
----------------------------

### _**1. Load Balancing**_  
 <details>
  <summary>Read More</summary>
  <ul>
<li>Traefik is a modern reverse proxy and load balancing server that supports layer 4 (TCP) and layer 7 (HTTP) load balancing.</li>
<li>It means to distribute incoming HTTP(S) and TCP requests from the Internet to front-end services that can handle these requests.</li>
<li>Its configuration can be defined in JSON, YML, or in TOML format.</li>
<li> It consists of entry point (frontend), service (backend), router (rules), middlewares (optional features).</li>
<li><a href="https://github.com/dikshita-git/RP_Ingress_security-IPv4_and_IPv6/tree/main/Codes/Hands-on_with_Traefik/Traefik_as_Loadbalancer">Click here</a> for demo</li>
</ul>
  
</details> 

### _**2. API Gateway**_  
 <details>
  <summary>Read More</summary>
  
  
</details> 

### _**3. Kubernetes Ingress**_  
 <details>
  <summary>Read More</summary>
  
 
</details> 

### _**4. Certificate Management**_  
 <details>
  <summary>Read More</summary>
  

</details> 
