##Instruction
Supposedly I have a network resource sitting behind a NAT/Firewall, from what I've learnt since those good old days when Windows 3.1/OS2 is still an irreplaceable high-tech mojo, the good and secure approach to accessing it from the public and/or another NAT network, is to establish an IPSec tunnel, which's broadly available in those low-end cheap-brand routers, but we're in the era of the Cloud Computing business, it's all about the efficiency and of course, the cost- how are we making our applications consume a network resource without compromising any existing hardware configurations, and/or buzzing around the corporate IT staffs just to make a minor change to say, IPChain, Routing tables, HAProxy blah and blah? Fortunately, we have invented EC.

###[Simulating Two-way Bi-directional Virtual Connectivity](https://github.com/Enterprise-connect/ec-sdk/wiki/EC-Agent#usage-scenario-three--simulating-server-via-gateway-two-way-bi-directional-virtual-connectivity)


####Requirement
1. An app, in an onprem network. I deployed it into a Cloud Foundry Bosh-Lite vm on my computer.
2. An EC Service [EC service](https://github.com/Enterprise-connect/ec-sdk/wiki/EC-Service). No service no go.
3. A Onprem MySQL database on an office computer.
4. A Cloud Foundry account. [predix.io](https://www.predix.io/registration/) in my case.
5. The [CF CLI](https://github.com/cloudfoundry/cli).
6. The [EC Agent artifact](https://github.com/Enterprise-connect/ec-sdk/tree/master/bin) 

*In a public Cloud*

Here I would like to emphasise that whether your app's in a public Cloud environment such as Amazon AWS, or simply behind an NAT, In this exercise, we need to ensure the gateway agent can be accessed from the public, hence the Reach-In happens. This time I will deploy the gateway into a Cloud Foundry Bosh-Lite vm. 

```shellscript
./ecagent_linux_sys -mod gateway -lpt {PORT} -zon helo-1f98-4ea8-ad48-a96d38ba2931 \
-sst https://helo-1f98-4ea8-ad48-a96d38ba2931.run.aws-usw02-pr.ice.predix.io \
-tkn <admin-token-in-VCAP_SERVICES> -dbg
```

*In another public Cloud*

I also deployed the client along with my springboot app into a Cloud Foundry instance. The application should make any TCP request via the `-lpt` port. In this case, the sql connection string should look like "host=localhost port=7790 .."

> The Cloud Foundry Java buildpack allows the usage of the command field in the manifest.yml. By using the command field, the start command is overridden by default. Thus, I need to add an additional command line just to launch my Springboot app. 

```shellscript
./ecagent_linux_sys -mod client -aid 191000 -hst wss://ec-chia-app-7.run.aws-usw02-pr.ice.predix.io/agent \
-lpt 7790 -tid 191001 \
-oa2 https://helo-a69c-4cc5-83bd-459aa307a307.predix-uaa.run.aws-usw02-pr.ice.predix.io/oauth/token \
-cid <id> -csc <secret> -dur 300 -dbg &

java -jar target/ec-client-demo-0.0.1-SNAPSHOT.jar -Dserver.port={PORT}
```

*In a onprem network*

Finally, I have pre-installed a linux debian vm with the mySQL server on it, so let's run the onprem server with the following command-
```shellscript
$\>./ecagent_linux_sys -mod server -aid 191001 -hst wss://ec-chia-app-7.run.aws-usw02-pr.ice.predix.io/agent \
-rht localhost -rpt 3306 -cid <id> -csc <secret> \
-oa2 https://helo-a69c-4cc5-83bd-459aa307a307.predix-uaa.run.aws-usw02-pr.ice.predix.io/oauth/token \
-dur 300 -dbg
```
The `-rht` should be replaced with any onprem hostname, as long as it can be reached by the server agent.
This usage scenario is quite similar to the [Three-way Connectivity which was introduced earlier](https://github.com/Enterprise-connect/ec-sdk/wiki/Three-way-Connectivity), except it's a Reach-in connectivity with a Springboot app.