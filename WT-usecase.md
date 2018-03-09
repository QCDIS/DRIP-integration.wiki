The sequence of calls can be executed with postman from [here](https://documenter.getpostman.com/view/3889785/wt-usecase/RVnVDKbv)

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


# WT application
## Register to docker-hub:
```
curl https://raw.githubusercontent.com/skoulouzis/DRIP/master/docs/playbooks/set_dockerhub_credentials2.yml?token=$ANS_TOKEN -o set_dockerhub_credentials2.yml
```
## Change the lines:
username: USER
password: PASSS 
email: XXXXX
## Post:
```
CONFIGURATION_ID=`curl -k -u $USER_USERNAME:$USER_PASSWORD -X POST -H "Content-type: text/plain" --data-binary @set_dockerhub_credentials2.yml $HOST/drip-api/user/v1.0/deployer/configuration/post`
```

## Deploy Configuration:
```
DEPLOY_ID=`curl -k -u $USER_USERNAME:$USER_PASSWORD -H "Content-type: application/json" -X POST -d "{\"provisionID\":\"$PROVISION_ID\",\"managerType\":\"ansible\",\"configurationID\":\"$CONFIGURATION_ID\"}" $HOST/drip-api/user/v1.0/deployer/deploy`
```
## Check output:
```
while IFS="=" read -r key value; do ANSIBLE_OUT[$key]="$value"; done < <(curl -k -u $USER_USERNAME:$USER_PASSWORD -X GET $HOST/drip-api/user/v1.0/deployer/$DEPLOY_ID | jq .ansibleOutputList | jq -r "to_entries|map(\"\(.key)=\(.value)\")|.[]")
for key in "${!ANSIBLE_OUT[@]}"; do curl -k -u $USER_USERNAME:$USER_PASSWORD $HOST/drip-api/user/v1.0/deployer/ansible/${ANSIBLE_OUT[$key]} 2>/dev/null | jq .result; done

```
## Deploy WT Configuration:
```
curl https://raw.githubusercontent.com/skoulouzis/DRIP/master/docs/composer_files/WT/wt.yml?token=$DOC_TOKEN -o docker-compose.yml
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

## Check if all services are deployed :
```
curl -k -u $USER_USERNAME:$USER_PASSWORD $HOST/drip-api/user/v1.0/deployer/$DEPLOY_ID | jq -r .managerInfo.stack_info | jq '.[] |  select(.replicas=="0/1")'
```
To check all services: 
```
curl -k -u $USER_USERNAME:$USER_PASSWORD $HOST/drip-api/user/v1.0/deployer/$DEPLOY_ID | | jq -r .managerInfo.stack_info
```
# Check application
## Get web frontend IP:
```
curl -k -u $USER_USERNAME:$USER_PASSWORD $HOST/drip-api/user/v1.0/provisioner/$PROVISION_ID | jq -r .deployParameters | jq '.[] | select(.role=="master")' | jq -r .ip
```
## Open a browser to the IP you got:
```
https://<host>:4200
```