# Post Scaling Plan for FedCloud (two medium VM)

## Post top level plan:
```
curl https://raw.githubusercontent.com/QCAPI-DRIP/DRIP-integration/master/plans/egi_scaling-level-0.yml -o egi_scaling-level-0.yml
PLAN_ID=`curl -k -u $USER_USERNAME:$USER_PASSWORD -X POST -H "Content-type: text/plain" --data-binary @egi_scaling-level-0.yml $HOST/drip-api/user/v1.0/planner/post/egi_scaling-level-0`
```

## Post lower level plans:
```
curl https://raw.githubusercontent.com/QCAPI-DRIP/DRIP-integration/master/plans/egi_scaling-A-level-1 -o egi_scaling-A-level-1.yml
curl -k -u $USER_USERNAME:$USER_PASSWORD -X POST -H "Content-type: text/plain" --data-binary @egi_scaling-A-level-1.yml $HOST/drip-api/user/v1.0/planner/post/1/egi_scaling-A-level-1/$PLAN_ID
```

```
curl https://raw.githubusercontent.com/QCAPI-DRIP/DRIP-integration/master/plans/egi_scaling-B-level-1 -o egi_scaling-B-level-1.yml
curl -k -u $USER_USERNAME:$USER_PASSWORD -X POST -H "Content-type: text/plain" --data-binary @egi_scaling-B-level-1.yml $HOST/drip-api/user/v1.0/planner/post/1/egi_scaling-B-level-1/$PLAN_ID
```

## Inspect uploaded plan:
```
curl -k -u $USER_USERNAME:$USER_PASSWORD -X GET $HOST/drip-api/user/v1.0/planner/$PLAN_ID/?format=yml
```

# Post Credentials:
For [EGI](https://github.com/QCAPI-DRIP/DRIP-integration/wiki/Post-EGI-FedCloud-Credentials)

For [EC2](https://github.com/QCAPI-DRIP/DRIP-integration/wiki/Post-Amazon-Credentials)

# Provision
## Provision Resources (It may take some time):
```
PROVISION_ID=`curl -k -u $USER_USERNAME:$USER_PASSWORD -H "Content-type: application/json" -X POST -d "{\"cloudCredentialsIDs\":[\"$CLOUD_CREDENTIAL_ID\"],\"planID\": \"$PLAN_ID\"}" $HOST/drip-api/user/v1.0/provisioner/provision`
```

## Inspect the provision details:

```
curl -k -u $USER_USERNAME:$USER_PASSWORD -X GET $HOST/drip-api/user/v1.0/provisioner/$PROVISION_ID | jq .
```

# Application Logging
## Post configuration
```
curl https://raw.githubusercontent.com/QCAPI-DRIP/DRIP-integration/master/docker-composer/logging/docker-compose.yml -o docker-compose.yml

CONFIGURATION_ID=`curl -k -u $USER_USERNAME:$USER_PASSWORD -X POST -H "Content-type: text/plain" --data-binary @docker-compose.yml $HOST/drip-api/user/v1.0/deployer/configuration/post`
```

## Inspect Configuration:
```
curl -k -u $USER_USERNAME:$USER_PASSWORD   $HOST/drip-api/user/v1.0/deployer/configuration/$CONFIGURATION_ID/?format=yml
```

## Deploy swarm cluster with docker composer configuration:
```
DEPLOY_ID=`curl -k -u $USER_USERNAME:$USER_PASSWORD -H "Content-type: application/json" -X POST -d "{\"provisionID\":\"$PROVISION_ID\",\"managerType\":\"swarm\",\"configurationID\":\"$CONFIGURATION_ID\"}" $HOST/drip-api/user/v1.0/deployer/deploy`
```

## Get log router IP:
```
LOG_ROUTER_IP=`curl -k -u $USER_USERNAME:$USER_PASSWORD $HOST/drip-api/user/v1.0/provisioner/$PROVISION_ID | jq -r .deployParameters | jq '.[] | select(.role=="master")' | jq -r .ip`
```

## Get logs of applications:
```
curl -H "Content-type: application/json"  http://$LOG_ROUTER_IP:8000/logs

``` 
## Deploy BEIA Configuration:
```

curl https://raw.githubusercontent.com/skoulouzis/DRIP/master/docs/composer_files/beia/docker-compose.yml?token=$DOC_TOKEN -o docker-compose.yml

CONFIGURATION_ID=`curl -k -u $USER_USERNAME:$USER_PASSWORD -X POST -H "Content-type: text/plain" --data-binary @docker-compose.yml $HOST/drip-api/user/v1.0/deployer/configuration/post`
```
## Inspect Configuration:
```
curl -k -u $USER_USERNAME:$USER_PASSWORD   $HOST/drip-api/user/v1.0/deployer/configuration/$CONFIGURATION_ID/?format=yml
```


## Deploy swarm cluster with docker composer configuration:
```
DEPLOY_ID=`curl -k -u $USER_USERNAME:$USER_PASSWORD -H "Content-type: application/json" -X POST -d "{\"provisionID\":\"$PROVISION_ID\",\"managerType\":\"swarm\",\"configurationID\":\"$CONFIGURATION_ID\"}" $HOST/drip-api/user/v1.0/deployer/deploy`
```


## Check if deployment has errors:
```
curl -k -u $USER_USERNAME:$USER_PASSWORD $HOST/drip-api/user/v1.0/deployer/$DEPLOY_ID | jq -r .managerInfo.services_info | jq '.[] | select(.error!="")'
```

# Check application
Get the IP addresses of the VMs:
```
curl -k -u $USER_USERNAME:$USER_PASSWORD -X GET $HOST/drip-api/user/v1.0/provisioner/$PROVISION_ID | jq .deployParameters
```
1. In chrome install [Host Switch Plus](https://chrome.google.com/webstore/detail/host-switch-plus/bopepoejgapmihklfepohbilpkcdoaeo) 
2. For each IP add the host *.beia.switch
3. Open http://graphite.beia.switch and http://grafana.beia.switch