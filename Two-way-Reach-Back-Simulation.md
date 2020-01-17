## Instruction
This scenario is probably by far the most popular usage amongst those PaaS/SaaS developers. Cloud Foundry as the default does not expose any built-in services to the public. Reasons aside, as a developer, I need a quickest way to access the Built-in services, such as the Redis, Postgres, for the purpose of debugging, or staged tests. EC Agent works like a mobile router, you may deploy it in 10-15 mins and gain the access to any type of platform, in this case, Reach-back in the Cloud Foundry. 

### [Simulating Two-way Bi-directional Virtual Connectivity](https://github.com/Enterprise-connect/ec-sdk/wiki/EC-Agent#usage-scenario-three--simulating-server-via-gateway-two-way-bi-directional-virtual-connectivity)
This technique is widely adopted in the container-based platform, e.g. Google Cloud, you may be given only one url for your stand-alone application but inside the container, you could run as many processes as you wish and no one won't even bother to ask why. I guess it serves the sole purpose of the pricing model, that's, the more memory being used, the costlier to customers like me.

#### Requirement
1. A local computer.
2. An EC Service [EC service](https://github.com/Enterprise-connect/ec-sdk/wiki/EC-Service)
3. A PostgresSQL Service Instance in Cloud Foundry.
4. A Cloud Foundry account. [predix.io](https://www.predix.io/registration/) in my case.
5. The [CF CLI](https://github.com/cloudfoundry/cli).
6. The [EC Agent artifact](https://github.com/Enterprise-connect/ec-sdk/tree/master/bin) 

And here's my setting would look like-

*In the Cloud*

Unlike the three-way model, what I'm trying to accomplish here is to access the built-in database in the platform. Thus, I would need to combine two modes (Gateway/Server) inside a same container to reaching-back the database. Here's the bash script should look like- 
```shellscript
./ecagent_linux_sys -mod gateway -lpt ${PORT} -zon helo-1f98-4ea8-ad48-a96d38ba2931 \
-sst https://helo-1f98-4ea8-ad48-a96d38ba2931.run.aws-usw02-pr.ice.predix.io \
-tkn <admin-token-in-VCAP_SERVICES> -dbg &

sleep 5;

./ecagent_linux_sys -mod server -aid abCdEf -hst ws://localhost:${PORT}/agent \
-rht localhost -rpt 5432 -cid <id> -csc <secret> \
-oa2 https://helo-a69c-4cc5-83bd-459aa307a307.predix-uaa.run.aws-usw02-pr.ice.predix.io/oauth/token \
-dur 300 -dbg
```
Note that dynamic `{PORT}` is still assigned to the gateway where the `-hst` which represents the gateway's whereabout, should become `ws://localhost:${PORT}/agent`. You would ask why? the answer is simply that both gateway/server are running inside a same container(a vm, to be precise). Here we add a `&` in the end of the gateway command, just to put the process to the background, and leave everything else as is.


*On my vm*

My final step is to run the client mode and attend to any TCP requests from my homegrown app. So far I have a Python script running the psycopg2 pip pkg against the PostgresSQL database inside Cloud Foundry via the agents. The setting for the client's as follows-
```shellscript
$\>./ecagent_darwin_var -mod client -aid hiJklM -hst wss://ec-chia-app-7.run.aws-usw02-pr.ice.predix.io/agent \
-lpt 7990 -tid abCdEf \
-oa2 https://helo-a69c-4cc5-83bd-459aa307a307.predix-uaa.run.aws-usw02-pr.ice.predix.io/oauth/token \
-cid <id> -csc <secret> -dur 300 -dbg
```
Here I use the gateway's public address (`-hst`) again from the Cloud Foundry and leave the debug (`-dbg`) on for the future trace.

Ta-da-a!