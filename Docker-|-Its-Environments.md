### Brief History
----------------------------
* Before Containerization: 

![](https://github.com/dikshita-git/RP_Ingress_security-IPv4_and_IPv6/blob/main/Page_images/History_of_issues.png)

While _Testing_, the software did not run properly in the Tester's machine as it runs smoothly in the developer's. Possible reasons predicted were:
            * Code Compatibility issues
            * Versions in programming languages, environments issues.
To resolve these issues, the technique of **Containerization** was driven into the picture. Thus, with this method, the Developer instead of sending the raw code base to the tester in order to test the software, now wraps up his code, its dependencies, environments etc. together and deposits in a container and ships/sends that container to the tester and later the tested software moves forward to the production.

In short, **_"Container------->_** is the software that wraps up all the parts of the code along with its dependencies into a single deployable unit that can be used or run in different systems and servers regardless of their different configurations.

This gave birth to **Microservices**---> which simply means: _Multiple isolated containers launched or run together_.

These microservices can be easily managed by using **Orchestration Tools** Eg: _Docker swarm, Kubernetes etc._

***

### CONTAINERS vs VM
----------------------

|   Criteria    |   Container   |        VM      |
| ------------- | ------------- |----------------|
|     OS        | * When containers put **OS** inside it, it puts only the **_Bare minimum parts_** of the OS required to run the software.
                  * It avoids the GUI, or other apps (music etc.) in the OS.
                  * Thus if the original OS is of 2GB then in containers, it might be of 70 MB.  |Content Cell  |
| ARCHITECTURE  | Content Cell  |Content Cell  |
| ISOLATION     | Content Cell  |Content Cell  |
| EFFICIENCY    | Content Cell  |Content Cell  |
| PORTABILITY   | Content Cell  |Content Cell  |
| SCALABILITY   | Content Cell  |Content Cell  |
| DEPLOYMENT    | Content Cell  |Content Cell  |