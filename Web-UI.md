## Introduction
- Web UI utility to manage EC operations like :-
    - **View** : Displays all EC agents information for a user.
    - **Maintain** : Performs CRUD operations for EC agent database for a user.
    - **Monitor** : Displays health status of EC agents and alrets/notifies for any issue.
    - **Settings** : User management console.
- Utilizes EC OAuth2 for security mechanism.
- Manage old cloud foundry users as well as new xcalr users.

## Design

[[/images/webui.png|EC Admin WebUI Design]]

## How to run

## Deploying Locally
- Clone [webui repository](https://github.com/Enterprise-connect/web-ui.git) from github.
````
git clone https://github.com/Enterprise-connect/web-ui.git
````
- Download [webui binary](https://github.com/Enterprise-connect/sdk/tree/v1.1beta/dist/webui)
````
curl https://raw.githubusercontent.com/Enterprise-connect/sdk/v1.1beta/dist/webui/webui_linux_sys.tar.gz  -o webui_linux_sys.tar.gz
````
- Extract the binary in webui folder
- Create webui.yml file
````
ec-config:
  conf:
    mod: api
    app: ec
    apt: ":17990"
    dbg: true
    tls: false
    oa2: <oauth2 url>
    cid: <developer id>
  #available in oauth2, api, and x:gateway for TLS purpose. ceredential can be used in both cred, and authGroup segments
  # cred:
  #   privateKey: <private-key>
  #   publicCrt: <public-cert>
````
- Launch webui command
````
./webui_{OS}_sys -cfg webui.yml
````
- The Oauth2 should be running in the background
- Oauth2.yml
````
ec-config:
  conf:
    mod: oauth2
    apt: ":17991"
    dbg: true
    tls: false
  cred:
    privateKey: <private-key>
    publicCrt: <public-cert>
  authGroup:
  - validation: sha
    isOwner: true
    privateKey: <private-key>
    publicCrt: <public-cert>
    description: "Cert description"
````
- Command to launch oauth2 with agent
````
./agent_{OS}_sys -cfg oauth2.yml
````

- Command to launch Oauth2 with docker
````
docker run -d -p 17991:17991 -v $(pwd)/agent_linux_sys:/build/agent \
-v $(pwd)/oauth2.yml:/build/oauth2.yml \
-v /home/ec/.ec:/root/.ec enterpriseconnect/webui:v1.1beta ./agent -cfg oauth2.yml
````

- Access the webui on URL - http://localhost:17990/v1.1beta/ec

## Deploying on EC2

- Create a micro EC2 instance with docker installed in it
- [Create load balancer and target group](https://github.com/Enterprise-connect/sdk/wiki/Create-Load-Balancer) 
- Add rules for '/v1.1beta/*' to access webui
- Open ports 17990-17993 in the security group
- Launch Oauth2 on EC2
- Once configuration is done use following command to launch webui
````
docker run -it -p 17993:17993 -v $(pwd)/webui.yml:/build/webui.yml \
-v /home/ec/.ec:/root/.ec enterpriseconnect/webui:v1.1beta ./webui -cfg webui.yml 
````
Input password and terminate docker and again run with following command.
````
docker run -d -p 17993:17993 -v $(pwd)/webui.yml:/build/webui.yml \
-v /home/ec/.ec:/root/.ec enterpriseconnect/webui:v1.1beta ./webui -cfg webui.yml
````
- Once the docker container is up and running access the webui by URL - 
  http(s)://elb-url/v1.1beta/ec 
 

### Using docker
- Prepare webui.yml file as shown above
- From same folder where webui.yml is placed run following command
````
docker run -it -p 17993:17993 -v $(pwd)/webui.yml:/build/webui.yml \
-v /home/ec/.ec:/root/.ec enterpriseconnect/webui:v1.1beta ./webui -cfg webui.yml 
````
Input password and terminate docker and again run with following command.
````
docker run -d -p 17993:17993 -v $(pwd)/webui.yml:/build/webui.yml \
-v /home/ec/.ec:/root/.ec enterpriseconnect/webui:v1.1beta ./webui -cfg webui.yml
````

## How to browse WebUI

- Goto your browser.
- Open link http://localhost:17990/ec in case of running locally
- For accessing webUI deployed on EC2 use http(s)://elb-url/v1.1beta/ec 

[[/images/login_page.png|Login Page]]

- Input your xcalr credentials(using cloud foundry credentials WIP) and click Sign-in.

[[/images/Oauth_page.png|Permission Grant Page]]

- In above page click on continue to use EC Admin WebUI. This will diaplay the entry page of WebUI.

[[/images/dashboard.png|Landing Page]]

## How to browse Swagger-UI for backend

- Goto browser and open link http://localhost:17990/v1.1beta/assets/swagger-ui/

[[/images/swagger-ui.png|Swagger UI]]