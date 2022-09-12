Though Kubernetes can be considered to be the most useful orchestration tool in today's world, but to secure the applications running inside it is also a crucial topic to be thought about. Exposing an application to Internet brings multiple ways of cyber threats and compromises thereafter affecting our application running.

This implies to putting us with 3 particular questions to answer!

1. How to expose the applications or K8s services outside the cluster "securely"?
2. How could we get a certificate for our running application/services?
3. How to secure the entire Kubernetes cluster?

Well, the common solution for all the above questions is ***TLS***. 

### TLS:
Acronym for Transport Layer Security, it is a protocol to make privacy and data exchange security while communication with the Internet very easier. A very common use-case for TLS would be encrypting the communication between a web application and a server most commonly like a web browser loading any website for instance.

Kubernetes too allows TLS but we need certificates to use the TLS. 

As per the <a href="https://kubernetes.io/docs/tasks/tls/managing-tls-in-a-cluster/">Official document of Kubernetes</a>, 

K8s provides an API  ***certificates.k8s.io*** which enables us to provision TLS certificates signed by a Certificate Authority (CA) that you control. These CA and certificates can be used by your workloads to establish trust.
***certificates.k8s.io*** API uses a protocol that is similar to the [ACME draft](https://github.com/ietf-wg-acme/acme/).
> <b>***Note:***</b> Certificates created using the certificates.k8s.io API are signed by a [dedicated CA](https://kubernetes.io/docs/tasks/tls/managing-tls-in-a-cluster/#configuring-your-cluster-to-provide-signing). It is possible to configure your cluster to use the cluster root CA for this purpose, but you should never rely on this. Do not assume that these certificates will validate against the cluster root CA.


## Cert-manager:

Now, since we know that we need a certificate for TLS, the next step engrosses ***how*** and ***where*** to manage them. This is where ***Cert-manager*** comes into picture.

Cert-manager as the name suggest is a certificate-management tool which can work with Kubernetes. It can handle the opertaions like Obtaining, renewing and using the SSL/TLS certificate. It is able to communicate with many Certificate Authorities like Lets Encrypt, HashiCorp Vault etc. and automatically issue the certificate which is valid. Additionall, it is also able to renew the certificates which are about to expire or in short we call it ***Certifcate Rotation***.


## Cainjector in Cert-manager:

It is a command-line tool which helps in configuring the CA certificates for:

* [Mutating Webhooks](https://kubernetes.io/docs/reference/access-authn-authz/admission-controllers/#mutatingadmissionwebhook):

    1. They allow to modify any Kubernetes resource (Eg:pod) request.

    2. Mutating Webhooks can modify the incoming objects. 

    3. Mutating Webhooks can do it by sending a patch in the response. Examples of mutating webhooks are, adding additional labels and annotations, injecting sidecar containers, etc.

* [Validating Webhooks](https://kubernetes.io/docs/reference/access-authn-authz/admission-controllers/#validatingadmissionwebhook):

    1. This webhook calls any validating webhooks which match the request. 

    2. Matching webhooks are called in parallel; if any of them rejects the request, the request fails. 

    3. This admission controller only runs in the validation phase; 

* [Conversion Webhooks](https://kubernetes.io/docs/tasks/extend-kubernetes/custom-resources/custom-resource-definition-versioning/#webhook-conversion):

    1. Versions can have different schemas, and conversion webhooks can convert custom resources between versions.

* [API Services](https://kubernetes.io/docs/reference/kubernetes-api/cluster-resources/api-service-v1/):

    1. APIService represents a server for a particular GroupVersion.