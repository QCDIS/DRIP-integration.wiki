The sequence of calls can be executed with postman from [here](https://documenter.getpostman.com/view/3889785/mog-usecase/RVnVG1P4)

# Post Plan for FedCloud (one mammoth VM)

## Post top level plan:
```
curl https://raw.githubusercontent.com/QCAPI-DRIP/DRIP-integration/master/plans/egi-mammoth-level-0.yml -o egi-mammoth-level-0.yml
PLAN_ID=`curl -k -u $USER_USERNAME:$USER_PASSWORD -X POST -H "Content-type: text/plain" --data-binary @egi-mammoth-level-0.yml $HOST/drip-api/user/v1.0/planner/post/egi-mammoth-level-0`
```

## Post lower level plan:
```
curl https://raw.githubusercontent.com/QCAPI-DRIP/DRIP-integration/master/plans/egi-mammoth-level-1.yml -o egi-mammoth-level-1.yml
curl -k -u $USER_USERNAME:$USER_PASSWORD -X POST -H "Content-type: text/plain" --data-binary @egi-mammoth-level-1.yml $HOST/drip-api/user/v1.0/planner/post/1/egi-mammoth-level-1/$PLAN_ID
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
LOG_ROUTER_IP=`curl -k -u $USER_USERNAME:$USER_PASSWORD $HOST/drip-api/user/v1.0/provisioner/$PROVISION_ID | jq -r .deployParameters[0].ip`
```

## Get logs of applications:
```
curl -H "Content-type: application/json"  http://$LOG_ROUTER_IP:8000/logs

``` 


# MOG application
## Deploy Configuration:
```
curl https://raw.githubusercontent.com/QCAPI-DRIP/DRIP-integration/master/docker-composer/MOG/docker-compose.yml -o docker-compose.yml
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
## Get switcher IP:
```
MASTER_IP=`curl -k -u $USER_USERNAME:$USER_PASSWORD $HOST/drip-api/user/v1.0/provisioner/$PROVISION_ID | jq -r .deployParameters | jq '.[] | select(.role=="master")' | jq -r .ip`
```
## Open a browser to the IP you got:
```
http://$MASTER_IP:5050
```

## Start the streamer:
```
docker run --name streamer -e inPort=2000 -e inPort2=2002 -e inPort3=2004 -e inPort4=2006 -e ipID1=$MASTER_IP -e ipID2=$MASTER_IP -e ipID3=$MASTER_IP -e ipID4=$MASTER_IP -e camnumber=4 mogpsantos/streamer
```