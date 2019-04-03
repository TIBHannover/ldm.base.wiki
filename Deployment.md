Here the possible deployments for the core distributions are explained. Each domain-specific distribution may choose one of these core deployments and further customize and/or extend it according to its own requirements.

The core distribution consists of four main components and a set of optional satellite components. The main components are the application, the DBMS, the search engine, and a load balancer. Figure D1 shows how these three components operate together.

**<p align=center>Figure D1: Communication and operation model of LDM base</p>**

The components are deployed onto hosts. A host can be a physical machine, a virtual machine, or a container. These main components may be deployed in various configurations. The simplest configuration is to install all the three components on a single host (C1). This is the recommended configuration for small to medium repositories that are planned to manage up to around 10000 datasets. C1 has low initial and maintenance costs. In C1, although the load balancer can not balance any load (as there is only one application instance), it is worth keeping it for traffic regulation, up/downtime management, HTTP header management.

For organizations that already have a (set of) DBMS or search engine in operation, also for those who plan to manage larger amount of data, the C1 configuration can be distributed among more than one host (C2). For example, each main component may be deployed into a separate host or they can be grouped and deployed together, e.g., load balancer and the search engine on one host, DBMS and the application on another. The benefits of deploying C2 is that the configuration is more flexible and a more likely to comply with the organization’s IT infrastructure. It also provides a better stability (but not necessarily a better availability). It is worth to mention that this configuration needs a higher degree IT support and usually costs more.

If the number of datasets managed by the system is too large, the system experiences high traffic (more than 100 concurrent users), there are complex processing tasks that are done on the server side (e.g., via Jupyter Notebooks), or reducing the single point of failure is important, then each of the main components can be duplicated (C3). The first candidate for duplication is the application. In this scenario two or more instances of the application are setup and connected to identical DBMS and search engine instances. Then the load balancer is configured to distribute the load between the application instances. This configuration not only reduces the response time to the end-user, it also reduces the chance of overall failure. C3 also allows system administrators to rollout application upgrades and other changes in a graceful way without fully interrupting the service. In more comprehensive deployments the DBMS and the search engine can also be duplicated. In this scenario it would be better to have load balancers for each service, e.g., a load balancer for all the BDMS instance and a load balancer for all the search engine instances. This decouples the application instances from the topology of the network as well as from the dynamics of running/failing the DBMS and the search engine instances.

Depending on the configuration, the satellite components can be deployed in different ways. The guideline here is that if the chosen component accesses the data deploy it close to the data source. The data source may be the DBMS or the search engine. If the organization rules does not allow deploying to those hosts, provision a standalone one.

## 1. Single Node Configuration (C1)
TBD
## 2. Distributed Configuration (C2)
TBD
## 3. Duplicated Configuration (C3)
TBD

