## Steps to create EC Gateway in Azure environment

- Login into Azure portal to create multiple components

#### Resource Group

- Go to home page and click on ‘Create a resource’ and search for ‘Resource Group’

[[/images/Azure_EC_Gateway/01create-resource-group.png|Create Azure Resource Group]]

- Select the azure subscription and give name for ‘Resource Group’

[[/images/Azure_EC_Gateway/02create-resource-group-basics.png|Create Resource Group - Basics]]

- Enter the tags

[[/images/Azure_EC_Gateway/03create-resource-group-tags.png|Create Resource Group - Tags]]

- If no errors in validation, click on Create button

[[/images/Azure_EC_Gateway/04create-resource-group-review.png|Create Resource Group - Review]]

- Once created, you will get popup and click on ‘Go to Resource’ and you should able to see page

[[/images/Azure_EC_Gateway/05resource-group-details.png|Resource Group Details]]


#### Virtual Network

- Go to Home and click on ‘Create a resource’ and search for 'Virtual Network'

[[/images/Azure_EC_Gateway/06create-vnet.png|Create Vnet]]

- Select the azure subscription, Resource group and Region and define name for virtual network(vnet)

[[/images/Azure_EC_Gateway/07create-vnet-basics.png|Create Vnet - Basics]]

- Click on ‘Next: IP Addresses’ for next page

[[/images/Azure_EC_Gateway/08create-vnet-ipaddresses.png|Create Vnet - IP Addresses]]

- Select the IPv4 address space and check if we have subnets available

- If we see message “This virtual network doesn’t have any subnets’, click on ‘Add subnet’ to create new subnets

- Select the subnet name and select the ‘Subnet address range’ and click on Add button

[[/images/Azure_EC_Gateway/09create-vnet-ipaddresses-addsubnet.png|Create Vnet - Add Subnets]]

- Click on ‘Next: Security’ and add accordingly and go to next page to define tags

- Define the tags as per standards and click on ‘Review & Create’ button

- If no validation errors, click on Create button

- It will take near 3 to 4 mins to create resource and click on ‘Go to resource’ once done and we can see page as follows -

[[/images/Azure_EC_Gateway/13vnet-details.png|Vnet details]]

#### Network Interfaces

- Go to home and click on ‘Create a resource’ and search for ‘Network Interfaces’ and then click on Add button to add new network interface

- Select the Subscription, Resource Group, Region, Virtual network , Network Security Group, subnet and define name for new Network Interface

[[/images/Azure_EC_Gateway/14create-network-interface-basics.png|Create Network Interface - Basics]]

- Define tags as per standards

- Create new Network Interface if no validation errors

[[/images/Azure_EC_Gateway/15network-interface-details.png|Network Interface - Details]]

#### Virtual Machine

- Search for ‘Virtual Machine’ in global search and click on Add

- Select Subscription, Resource Group, Region, Image, Administrator account settings, Inbound ports (Select all 22, 80 and 443) and name the virtual machine

[[/images/Azure_EC_Gateway/17create-virtualmachine-basics1.png|Create Virtual Machine - Basics]]

- Change the disk settings if required

- In ‘Networking’ page, select ‘Virtual Network’, ‘Subnet’ and leave the other options default

[[/images/Azure_EC_Gateway/20create-virtualmachine-networking.png|Create Virtual Machine - Networking]]

- Make changes in ‘Management’ page if required

- Make changes in ‘Advanced’ if required

- Add tags as per standards

- Create the Virtual Machine, if no validation errors found

#### Azure Application Gateway

Note: This is same load balancer in AWS

- Go to Home and click ‘Create new resource’ and search for ‘Application gateway’

- Select the Subscription, Resource Group, Region and name the new application gateway

[[/images/Azure_EC_Gateway/26create-application-gateway-basics1.png|Create Application Gateway - Basics]]

- Select the Availability Zone, vnet

- If you see error message ‘Subnet must only have application gateway’, click on ‘Manage subnet configuration’ and create new subnet just for application gateway

[[/images/Azure_EC_Gateway/27create-application-gateway-basics2.png|Create Application Gateway - Basics]]

- Click on ‘+Subnet’ and give the details as follows and click OK

[[/images/Azure_EC_Gateway/28create-application-gateway-addsubnet.png|Create Application Gateway - Add Subnet]]

- Back to create application gateway page by clicking on ‘Create an application gateway’

- If you see the error message as follows, Open new tab and go to Home and search for ‘Network Security Groups’ in global search and click on NSG that you are trying to apply for application gateway

[[/images/Azure_EC_Gateway/29create-application-gateway-subnet-error.png|Network Security Groups - update]]

- Click on ‘Inbound security rules’ and add new rule as follows – 

[[/images/Azure_EC_Gateway/31nsg-add-inbound-security-rules.png|Network Security Groups - Add Inbound rules]]

Note: Please check with vnet admin for possible allowed ports

Come back to create gateway screen and error should gone now

- Select the ‘Frontends’. Please check with vnet for this gateway

[[/images/Azure_EC_Gateway/32create-application-gateway-frontends.png|Create Application Gateway - Add Frontend point]]

- For ‘Backends’ section, click on ‘Add a backend pool’ and name it and select the VM that created in previous step and click on Add

[[/images/Azure_EC_Gateway/33create-application-gateway-backendpool.png|Create Application Gateway - Add Backend pool]]

- Go to Next page for configurations and add routing rules and add Listeners -

[[/images/Azure_EC_Gateway/34create-application-gateway-rules-listener.png|Create Application Gateway - Create Rules - Add Listener]]

- Go to ‘Backend targets’, select the backend pool create before and select the ‘HTTP Settings’ if created already. If not click on ‘Create new’ link and create new HTTP Setting

[[/images/Azure_EC_Gateway/35create-http-settings.png|Create Application Gateway - Add HTTP Settings]]

- Create tags as per standards for ‘Create application gateway’ and create new azure application gateway

Note: It will take approximately 15 mins to create azure application gateway

#### Deploy EC gateway in Virtual Machine

- SSH into the machine and execute the following commands to download and ready with agent

```buildoutcfg
wget https://github.com/Enterprise-connect/sdk/blob/v1.1beta.fukuoka.2730/dist/agent/agent_linux_sys.tar.gz?raw=true

mv 'agent_linux_sys.tar.gz?raw=true' agent_linux_sys.tar.gz

tar -xvzf agent_linux_sys.tar.gz

```

- Create gateway.yml

```buildoutcfg
ec-config:
  conf:
    mod: gateway
    gpt: ":80"
    zon: {ec-service-id/zone-id}
    grp: {ec-service-group-name}
    sst: {ec-service-uri}/v1beta
    dbg: true
    tkn: {ec-service-admin-token}
    hst: ws://{gateway ip address}/agent
    cps: 5

```

- Run the below command to start the gateway - 

```buildoutcfg
./agent -cfg gateway.yml & 
```

- ```curl http://{gateway ip address}/health``` – to confirm gateway health

- If you are not able to access the health, please check the health probes and it must be as –

[[/images/Azure_EC_Gateway/36health-probe.png|Health Probes]]