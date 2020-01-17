## Introduction
The service APIs categorised into four groups-
- User Settings API.
- Health API.
- Reporting API.
- Account Management API.

APIs are listed in the Swagger UI which can be found in `<service_uri>/v1/index/`. The URI's also available in your [VCAP_SERVICE after the `cf bs`command.](https://github.com/Enterprise-connect/ec-sdk/wiki/Create-EC-Service)

#### User Settings API
To get the agent Ids/detail when in the Client/Server mode, and to validate the token. The API requires a Bearer token.

#### Health API
To verify the health status of the running service. (Deprecated)

#### Security API
This API includes submitting the CSR (DER) for the certificate as well as retrieving the existing certificate. The service is backed by the GE Digital CA.

#### Reporting API
This API is mainly called by the agent to report the current usage in bytes.

#### Account Management API
To add,delete,update (deprecated), and to get the current agent account Ids/detail.
