### Instruction
This tutorial presumed that you have installed the [Cloud Foundry CLI](https://github.com/cloudfoundry/cli), have an active account with the [platform](https://www.predix.io), and had previously deployed a Cloud Foundry UAA instance.
> Strictly speaking, there's no need to participate a specific platform just to own an UAA instance, available options are 1) to build/deploy your own [UAA instance](https://github.com/cloudfoundry/uaa), 2) or you may use the provisioned service available from a Cloud Foundry Partner, e.g. [predix.io](https://www.predix.io/docs#Q0CoIStl)

### Step-through Commands
```bash
~/.$ cf cs enterprise-connect Beta <service_name> -c \
'{"trustedIssuerIds":["https://<predix-uaa-instance-uri>/oauth/token"]}'
```

```bash
~/.$ cf bs cs <gateway_mode_agent_application> <service_name>
```

```bash
~/.$ cf env <gateway_mode_agent_application>
...
{
    "credentials": {
     "ec-info": {
      "ids": [
       "iSDjhs",
       "HzhGUD"
      ],
      "trustedIssuerIds": [
       "https://67c431e9-29e8-49e5-95b2-105660686261.predix-uaa.run.aws-usw02-pr.ice.predix.io/oauth/token"
      ],
      "admin-token": "YWRtaW46OUVEMTkxdEBJMTMxOTY3YjgtOWQ4My00ZmRhLWFkNjAtNDU0ZDNjNjFiMWY1"
     },
     "service-uri": "https://131967b8-9d83-4fda-ad60-454d3c61b1f5.run.aws-usw02-pr.ice.predix.io",
     "usage-doc": "https://github.com/Enterprise-connect/ec-sdk/wiki",
     "zone": {
      "http-header-name": "Predix-Zone-Id",
      "http-header-value": "131967b8-9d83-4fda-ad60-454d3c61b1f5",
      "oauth-scope": "enterprise-connect.zones.131967b8-9d83-4fda-ad60-454d3c61b1f5.user"
     }
    },
    "label": "enterprise-connect",
    "name": "chia-ec-43",
    "plan": "Beta",
    "provider": null,
    "syslog_drain_url": null,
    "tags": [],
    "volume_mounts": []
   }
}
...
```

#### Add the above oauth-scope to your client/user in the UAA Authority
- [Add the EC scope to UAA](https://docs.cloudfoundry.org/adminguide/uaa-user-management.html)

#### What are the EC Service APIs?
- [EC APIs quick review](https://github.com/Enterprise-connect/ec-sdk/wiki/EC-Service-APIs)

Until now, you should have a EC service handy, we may begin [deploying the EC Agent](https://github.com/Enterprise-connect/ec-sdk/wiki/EC-Agent)