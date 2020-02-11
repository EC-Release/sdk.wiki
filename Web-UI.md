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

### Using docker
- Prepare a [run.env](https://github.com/Enterprise-connect/oci/blob/v1.1beta/spec/web-ui/run.env) file
- From same folder where run.env is placed run following command
```` 
docker run -p 17990:17990 -p 17991:17991 --env-file run.env \
-it enterpriseconnect/webui:v1.1beta
````

[Check this for more details on running Web UI](https://github.com/Enterprise-connect/web-ui/tree/v1.1beta#how-to-run)

## How to browse WebUI

- Goto your browser.
- Open link http://localhost:17990/ec

[[/images/login_page.png|Login Page]]

- Input your xcalr credentials(using cloud foundry credentials WIP) and click Sign-in.

[[/images/Oauth_page.png|Permission Grant Page]]

- In above page click on continue to use EC Admin WebUI. This will diaplay the entry page of WebUI.

[[/images/dashboard.png|Landing Page]]

## How to browse Swagger-UI for backend

- Goto browser and open link http://localhost:17990/v1.1beta/assets/swagger-ui/

[[/images/swagger-ui.png|Swagger UI]]