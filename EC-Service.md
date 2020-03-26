## Introduction
Currently built in Cloud-Foundry, the EC Service is a Single-Tenant, Self-contained, Async-Ops microservice. The service breaks down into the following functions-
* Usage reporting.
* System performance/health check.
* Account managing.
* Security validation.
* Two-way digital certs.
* Management UI.

EC service is being endorsed by the GE security team and is on-track moving towards the GA release. (Mid-Feb-2017)

## Usage Chart
![alt tag](/Enterprise-connect/ec-misc-docs/raw/master/docs/Predix%20Overall%20Architecture.png)

## Revision and Upgrade
![alt tag](/Enterprise-connect/ec-misc-docs/raw/master/docs/EC-BG-Deploy.png)

## Requirement
- [Cloud Foundry CLI](https://github.com/cloudfoundry/cli)
- A Cloud Foundry Org/Space. [Free Offered from GE Digital](https://www.predix.io/registration/)

## Availability
- [GE Digital. GA Release](https://www.predix.io/catalog/services) 
- Google Cloud. In planning.
- Amazon AWS. In planning.
- Microsoft Azure. In planning.
- Heroku. In planning.

## Deployment with Cloud Foundry
### For Internal Users
1. Review [Internal Misc Docs](https://devcloud.swcoe.ge.com/devspace/pages/viewpage.action?pageId=1102536493).
2. [Setup your own Single-Tenant EC Service](https://github.com/Enterprise-connect/sdk/wiki/Create-EC-Service).

### For External Users
1. [Create a CF account](https://www.predix.io/registration/).
2. [Create an OAuth2 Instance. See Predix.io UAA](https://www.predix.io/docs/?b=#Q0CoIStl).
3. [Setup your own Single-Tenant EC Service](https://github.com/Enterprise-connect/sdk/wiki/Create-EC-Service).

## Deployment with AWS
1. Create EC Service in CF as above.
2. [Setup AWS environment and deploy gateway](https://github.com/Enterprise-connect/sdk/wiki/AWS-Gateway)

## Next Step
- [Deploy the EC Agent](https://github.com/Enterprise-connect/sdk/wiki/EC-Agent).
