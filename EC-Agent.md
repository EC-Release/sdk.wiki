* [Introduction](#introduction) 
* [Design Concept](#design-concept) 
* [Architecture](#architecture) 
   * [Transport](#transport)
      * [Network Topology](#network-topology)
      * [Connectivity Group](#connectivity-group)
   * [Load-Balancing](#load-balancing)
      * [Cloud Foundry](#cloud-foundry)
      * [Self-Provision](#self-provision)
   * [Deployment (Agent in binary)](#deployment-agent-in-binary)
      * [Usage scenario one](#cloud-foundry)
      * [Usage scenario two](#self-provision)
      * [Usage scenario three](#self-provision)
   * [Software Process (Agent in shared library)](#deployment-Agent-in-binary)
      * [Process scenario one- Four-way Three-app Bi-directional Connectivity](#cloud-foundry)
      * [Process scenario two- Four-way Two-app Bi-directional Server-via-Gateway Connectivity](#self-provision)
      * [Process scenario three- Four-way Two-app Bi-directional Client-via-Gateway Connectivity](#self-provision)
* [More](#more)

## Introduction
You're here because that you might've completed the EC service deployment, and are ready to launch the powerful tool. The EC Agent holds the core functionalities and plays a key role of the overall data flow/connectivity. I would recommend to [clone the sdk](https://github.com/Enterprise-connect/sdk) and have a glance at the [Agent CLI options](https://github.com/Enterprise-connect/sdk/blob/master/README_ecagent.md) if this were your very first experience with the Agent.

## Design Concept
![Moderator](/Enterprise-connect/ec-misc-docs/blob/master/docs/moderator-session.png?raw=true)

## Architecture
During my [whiteboard discussion](/Enterprise-connect/ec-misc-docs/blob/master/docs/multiplex-concept.jpg?raw=true) with [Dr. Nishida Yoshifumi, the co-chair member of IETF](https://www.linkedin.com/in/yoshifumi-nishida-0ab336), it came to a conclusion that's to make EC conformed to the design pattern of the TURN protocol (Traversal Using Relays around NAT, [RFC5766](https://tools.ietf.org/html/rfc5766)) for the sake of its extendibility, sustainability, and compatibility of mass-computing (Cloud Computing), thus, EC Agent essentially equips with three explicit functional modes- Client, Server, and Gateway, of each may operate independently without one another. 

When in the "Client" mode, the agent provisions a resource access and is subsumed by host applications whereas the "Server" which has sole access to a target resource, is tasked to transmitting the data flow between the resource and a Gateway. 

The Gateway mode handles security handshakes, IP filtering, and seeks for the permission from a EC service instance by passing on the Client/Server credentials to authorising requests. Upon authenticated, the Gateway will then perform two-way binding (Client/Server), induce a session, and then signify requesters for the readiness.

### Transport 
#### Network Topology
![alt tag](/Enterprise-connect/ec-misc-docs/raw/master/docs/network-topology.png)

The "Group" is one major security feature of EC. The group configuration helps users to partition their resources and to divide users' access into several network segments accordingly. When a pair of server/client agent Ids are not configured in a same group, the connectivity between the server and the client will not be permitted.   

#### Connectivity Group
![alt tag](/Enterprise-connect/ec-misc-docs/raw/master/docs/group-model.png)

### Load-Balancing
#### Cloud Foundry
![alt tag](/Enterprise-connect/ec-misc-docs/raw/master/docs/EC-LB-CF.png)

#### Self-Provision
![alt tag](/Enterprise-connect/ec-misc-docs/raw/master/docs/EC-LB-Self.png)

### Deployment (Agent in binary)
#### Usage scenario one- [Four-way Bi-directional Virtual Connectivity](https://github.com/Enterprise-connect/sdk/wiki/Four-way-Connectivity)
![alt tag](/Enterprise-connect/ec-misc-docs/raw/master/docs/Agent_3way.png)

#### Usage scenario two- [Simulating Client-via-Gateway Two-way Bi-directional Virtual Connectivity](https://github.com/Enterprise-connect/sdk/wiki/Two-way-Reach-In-Simulation)
![alt tag](/Enterprise-connect/ec-misc-docs/raw/master/docs/Agent_2way_gs.png)

#### Usage scenario three- [Simulating Server-via-Gateway Two-way Bi-directional Virtual Connectivity](https://github.com/Enterprise-connect/sdk/wiki/Two-way-Reach-Back-Simulation)
![alt tag](/Enterprise-connect/ec-misc-docs/raw/master/docs/Agent_2way_gc.png)

### Software Process (Agent in shared library)
#### Process scenario one- Four-way Three-app Bi-directional Connectivity
![alt tag](/Enterprise-connect/ec-misc-docs/raw/master/docs/Agent_3way_thd.png)

#### Process scenario two- Four-way Two-app Bi-directional Server-via-Gateway Connectivity
![alt tag](/Enterprise-connect/ec-misc-docs/raw/master/docs/Agent_3way_thd_gc.png)

#### Process scenario three- Four-way Two-app Bi-directional Client-via-Gateway Connectivity
![alt tag](/Enterprise-connect/ec-misc-docs/raw/master/docs/Agent_3way_thd_gs.png)

The above diagrams should cover most use cases in general. However, you may single out the gateway mode and deploy it on a remote computing device whilst combining client/server mode for your benchmark/performance test, like I've been doing for the EC integration test.

## More
Next, let's go through some use cases for the agent deployment-

- [Four-way Connectivity](https://github.com/Enterprise-connect/sdk/wiki/Four-way-Connectivity)
- [Simulating Two-way Reach-back](https://github.com/Enterprise-connect/sdk/wiki/Two-way-Reach-Back-Simulation)
- [Simulating Two-way Reach-in](https://github.com/Enterprise-connect/sdk/wiki/Setup-the-EC-Agent)

Revision: authored by A. Yasuda.