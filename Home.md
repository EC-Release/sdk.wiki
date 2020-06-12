## What's EC?

EC stands for "Enterprise-Connect", is a professional assembly led by a group of software researcher, and developers (ec-research@ge.com) who have common vision of the de-centralisation network, currently sponsored by General Electric.

## What's the EC Agent?

Born in GE Global Research Centre, with `Software-Define-Network` as the design principle, The Agent is a Four-way three-mode reach-in/out cluster-able software switch. The functional components currently consist of connection utility, a cert-based cipher runtime. and open-source plugins. The Agent was designed as a network security layer, which is applicable in TCP-based industrial use cases. [See Agent](https://github.com/Enterprise-connect/sdk/wiki/EC-Agent) Since '16, the agent runtime has been servicing GE industrial business units such as Power, Aviation, Healthcare, and continue service amongst the global customers in many interesting business use cases.

## What's the EC Service? Where to find?

The Agent in the traditional modes (client, server, gateway) is employed by a managed service for billing purpose. [See EC-Service](https://github.com/Enterprise-connect/sdk/wiki/EC-Service)

## Is EC secure?

By default, EC offers several security mechanisms to ensure data streams securely. Enclosed security options as follows-
- Auto-Refresh OAuth2 Token validation.
- IPv4/IPv6 Whitelist/Blocklist. Whitelist's IETF CIDR compliant.
- Two-way TLS/SSL Certificate verification.
- EC Agent support X.509 Cert Request. (ECDSAWithSHA256, ECDSAWithSHA384, ECDSAWithSHA512)
- Digital-Signed Certificate Service available via APIs.
- Zone-Id verification.
- Cert Authentication.
- Single-tenant.

## What does the SDK include?

The SDK contains the EC Agent in the form of binaries, distribution packages, libraries, and examples available currently in Java, Python, and nodejs.

## Who the SDK may appeal to?

Developers, computing service providers, and/or ISVs.

Sounds exciting? [let's get it started!](https://github.com/Enterprise-connect/sdk/wiki/EC-Service)

## Why EC? Why not IBM Bluemix, Mulesoft, or OpenVPN?

Let's begin with the OSI model. EC provides solutions at the layer of TCP packet, it's a dependency layer to many internet protocols such as HTTP/Websocket, FTP, etc, which oversees the application/presentation layers. The OpenVPN's a software tunneling utility which heavily relies on a network configuration, e.g. tcp port, traffic redirection, is widely adopted for larger computer networks. The usage may vary based on the company's network security policy.

Mulesoft provides a series of managed packages to help API developers in better organising also virtualising provisioned services at the HTTP-level. The company also created a product-line so called "Connectors" available in a subscription model, which helps delivering "APIs" with many other Cloud platforms. Again, all in HTTP layer.

Whilst some of the case studies are still being developed for EC, EC's commissioned to help solutions such as Mulesoft, Amazon AWS Blobstore, rabbitMQ, redis at the deeper TCP/UDP layer. The EC Agent securely engages heavy data flow at the TCP packet level, targeting lightweight/sturdy adoption, delivers uncompromised data quality, and makes itself more application-friendly for developers. EC establishes bi-direction, full-duplex **streaming (not event-driven)** between its host applications/resources and at the same time, leaves the development experience intact. EC also supports video/audio streaming standards E.g. H.264. to-be continue