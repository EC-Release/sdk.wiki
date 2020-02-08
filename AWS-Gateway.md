Provision EC gateway in AWS environment

## EC connectivity with predix gateway

[[/images/EC-Predix-Gateway.png|EC with predix gateway]]

## EC connectivity with aws gateway

[[/images/EC-AWS-Gateway.png|EC with aws gateway]]

## Steps to create Gateway in AWS environment

- Provision an EC2 instance in VPC with requirements

    AMI with built-in Docker

    CPU x1

    1G Memory
- [Create load balancer and create rules to redirect traffic to EC2 instance](https://github.com/Enterprise-connect/sdk/wiki/Create-Load-Balancer) in AWS VPC
- Identify the pretty name for the gateway URL and [create the DNS request]( https://dnsrequest.corporate.ge.com/home ) with load balancer URL
- [Create SSL request](https://certificates.ge.com/) and get the SSL certificates for gateway URL
- Deploy gateway in EC2 instance

    Execute below commands to download and install –

    **Note**: Replace _{Agent-Version}_ with appropriate agent version. Latest stable version - _v1.hokkaido.212_
Replace _{OS}_ with host OS like _linux/windows/Darwin_

    ```
    # Download the latest version of agent – 
    curl https://raw.githubusercontent.com/Enterprise-connect/sdk/{Agent-Version}/dist/ecagent_{OS}_sys.tar.gz -o ecagent_{OS}_sys.tar.gz

    tar -xvzf ecagent_{OS}_sys.tar.gz
    ```

    Create an yml for gateway as follows – 
    ```
    ec-config:
      conf:
        mod: gateway
        gpt: "{Gateway port in quotes}"
        zon: {EC zone id}
        grp: {EC subscription group}
        sst: {EC service URI}
        dbg: {true/false}
        tkn: {EC service admin token}
        hst: https://{gateway URL}
        cps: {Number of gateway instaces}
      creds:
        <developer-id>:
        privateKey: <pvk-base46>
        publicKey: <pbk-base64>
        passphrase: <pvk-passphrase-base64>
    ```

    Execute below command to run the gateway

    ```
    ./ecagent -cfg gateway.yml
    ```

    _mod_: Agent mode – gateway/server/client. If we are deploying gayeway, value would be gateway

    _gpt_: Gateway port. This is the port we can talk to gateway via load balancer. Please check the target group settings to get the registered port number

    _zon_: EC subscription zone id

    _grp_: EC subscription group

    _sst_: EC service URI

    _dbg_: ‘true’ to enable debug mode

    _tkn_: EC service admin token

    _hst_: Gateway URL. Please note ‘https’ in front of URL and no ‘/agent’ at the end

    _cps_: Number of gateway instances

    Other fields not required to change

- Deploy server agent in target environment

    Download the agent as in gateway step

    Server script -

    ```
    # By default, agent script will use the system proxy settings. Please export, if we have to use customize them.
    export HTTP_PROXY={custom proxy URL}
    export HTTPS_PROXY={custom proxy URL}
    export http_proxy={custom proxy URL}
    export https_proxy={custom proxy URL}
    export NO_PROXY={no proxy URL’s separated by comma}
    export no_proxy={no proxy URL’s separated by comma}

    ./ecagent -mod server -aid {server agent id} \
    -grp {EC subscription group} \
    -cid {UAA client id} -csc {UAA client secret} -dur {duration in secs} \
    -oa2 {UAA OAUTH2 URL} \
    -hst wss://{Gateway URL}/agent \
    -sst {EC service URL ending with predix.io} \
    -zon {EC service zone} \
    -rht {Target system host name/ip} -rpt {Target system port} -dbg
    ```

- Below is the alternative way to deploy server agent with yml file

    Download the agent as in gateway step

    server.yml

    ```
    ec-config:
      conf:
        mod: server
        zon: {EC service zone}
        grp: {EC subscription group}
        sst: https://{service-uri}/v1beta
        hst: wss://{Gateway URL}/agent
        dbg: true{/false}
        cid: {UAA client id}
        csc: {UAA client secret}
        oa2: {UAA OAUTH2 URL}
        dur: {duration in secs}
        aid: {server agent id}
        rpt: "{Target system port}"
        rht: {Target system host name/ip}
        #plg: true
       cps: 5
    ```

    Run the below command to start server agent

    ```
    ./ecagent -cfg server.yml
    ```
- Deploy client agent in source environment

    Download the agent as in gateway step

    Follow the same steps in server step for proxy settings

    Client script - 
    ```
    ./ecagent -mod client \
    -aid {client agent id} -tid {server agent id} \
    -grp {EC subscription group} \
    -cid {UAA client id} -csc {UAA client secret} -dur {duration in secs} \
    -oa2 {UAA OAUTH2 URL} \
    -hst wss://{Gateway URL}/agent \
    -lpt {local port} -dbg
    ```

- Below is the alternative way to deploy client agent with yml file

    Download the agent as in gateway step

    client.yml

    ```
    ec-config:
      conf:
        mod: client
        zon: {EC service zone}
        grp: {EC subscription group}
        sst: https://{service-uri}/v1beta
        hst: wss://{Gateway URL}/agent
        dbg: true{/false}
        cid: {UAA client id}
        csc: {UAA client secret}
        oa2: {UAA OAUTH2 URL}
        dur: {duration in secs}
        tid: {server agent id}
        aid: {client agent id}
        lpt: "{local port}"
        cps: 5
    ```

    Run the below command to start client agent

    ```
    ./ecagent -cfg client.yml
    ```
- For VLAN client

    Download the VLAN binary as follows – 

    ```
    curl https://raw.githubusercontent.com/Enterprise-connect/sdk/{Agent-Version}/plugins/vln/vln_linux_sys -o vln_linux_sys

    chmod +x vln_linux_sys
    ```

    Client script - 

    ```
    ./ecagent -mod client \
    -aid {client agent id} -tid {server agent id} \
    -grp {EC subscription group} \
    -cid {UAA client id} -csc {UAA client secret} -dur {duration in secs} \
    -oa2 {UAA OAUTH2 URL} \
    -hst wss://{Gateway URL}/agent \
    -lpt {local port} -rpt {list of target system ip’s separated by comma}  \
    -dbg -plg -vln
    ```
    Note: For VLAN, client script must always run with admin privileges

    plugins.yml - 
    ```
    --- 
    ec-plugin: 
      vlan: 
        command: ./vln_linux_sys
        ips: {Target system IP’s separated by comma}
        status: active
    ```

- Test the connectivity with client program or tool