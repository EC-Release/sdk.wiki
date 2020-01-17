## Introduction
Okay up 'til now, we've been poking through some tedious charts and have some knowledge in terms of how the EC Agent works. Let's put the [Network (Agent in Binary) architecture](https://github.com/Enterprise-connect/ec-sdk/wiki/EC-Agent#network-agent-in-binary) into some actions.

### [Four-way Bi-directional Virtual Connectivity](https://github.com/Enterprise-connect/ec-sdk/wiki/EC-Agent#usage-scenario-one--Four-way-bi-directional-virtual-connectivity)
In this exercise, I used my machine as the Agent client/server as two separate processes, and deployed the Agent as the Gateway mode with an existing [EC service](https://github.com/Enterprise-connect/ec-sdk/wiki/EC-Service) into a Cloud Foundry instance hosted by the GE Digital..

#### Requirement
1. A local computer.
2. An EC Service [EC service](https://github.com/Enterprise-connect/ec-sdk/wiki/EC-Service)
3. A Cloud Foundry account. [predix.io](https://www.predix.io/registration/) in my case.
4. The [CF CLI](https://github.com/cloudfoundry/cli).
5. The [EC Agent artifact](https://github.com/Enterprise-connect/ec-sdk/tree/master/bin) 

And here's my setting look like-

*Gateway Mode*

Like it was mentioned earlier, I deployed the Agent as the gateway into the Cloud Foundry. That's said, in order to deploy the agent as an app, I utilised the [CF binary buildpack](https://docs.cloudfoundry.org/buildpacks/binary/index.html) along with a bash, [the example's available in the SDK.](https://github.com/Enterprise-connect/ec-agent-cf-push)
```shellscript
./ecagent_linux_sys -mod gateway -lpt ${PORT} -zon helo-1f98-4ea8-ad48-a96d38ba2931 \
-sst https://helo-1f98-4ea8-ad48-a96d38ba2931.run.aws-usw02-pr.ice.predix.io \
-tkn <admin-token-in-VCAP_SERVICES> -dbg
```
The `${PORT}` will be dynamically assigned by the CF controller, we just need to tag on it. The `-dbg` helps me to spot any anomaly in the CF logs. The CF is running a amd64 linux distribution.


*Server Mode*

To launch the EC agent locally takes some parameters. But first I would need to find out the url for my gateway app for both client/server modes to connect to (`cf a | grep <my-gateway-app-name>`). The gateway will accept a websocket request with the path `/agent` whereas the `/health`, will return the current usage metering, memory, and more. The combination of `-cid`, `-csc`, `-oa2` and `-dur` helps me to refresh my OAuth token issued by my own UAA instance, this's particularly useful when we conduct a reach-back in a Cloud Foundry. For instance, accessing the PostgresSQL database inside a Cloud Foundry, my UAA token is very likely expired in next 12 hours, the Service will deny the access due to a security reason, and your connection is subject to the termination.
```shellscript
$\>./ecagent_darwin -aid 191001 -hst wss://ec-chia-app-7.run.aws-usw02-pr.ice.predix.io/agent \
-rht localhost -rpt 5432 -cid <id> -csc <secret> \
-oa2 https://helo-a69c-4cc5-83bd-459aa307a307.predix-uaa.run.aws-usw02-pr.ice.predix.io/oauth/token \
-dur 300 -mod server
```
Don't forget to configure what resource (`-rht`,`rpt`) we would like to access, since I'm access my local postgresSQL instance, my setting should be `localhost` with a port# `5432` by default.

*Client Mode*

There're two fundamental differences in the setting between Server/Client modes. 1) When in the client mode, we don't need to set the resource (`-rht`,`rpt`) whereas the server mode does. 2) client would need a local port `-lpt` for an application access. In my case, I used the Postgres SQLAdmin to access my own database, but instead of accessing it directly, I set a routing with the gateway inside the Cloud Foundry, just so to present the idea. 
```shellscript
$\>./ecagent_darwin -mod client -aid 191000 -hst wss://ec-chia-app-7.run.aws-usw02-pr.ice.predix.io/agent \
-lpt 7990 -tid 191001 \
-oa2 https://helo-a69c-4cc5-83bd-459aa307a307.predix-uaa.run.aws-usw02-pr.ice.predix.io/oauth/token \
-cid <id> -csc <secret> -dur 300
```

Finally, if you don't wish to refresh the token for the Server/Client modes, you can simply discard these four parametres (`-cid`, `-csc`, `-oa2`, `dur`) by introducing the option `-tkn` as part of the command.
