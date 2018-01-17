## Deploy swarm cluster with docker composer configuration:

This will deploy swarm on all VMs described in the deployment description (see [here](https://qcapi-drip.github.io/DRIP-integration/resource_DeployController.html#resource_DeployController_getIds_GET) and [here](https://qcapi-drip.github.io/DRIP-integration/resource_DeployController.html#resource_DeployController_delete_DELETE) on how to get stored deployments)


```
DEPLOY_ID=`curl -k -u $USER_USERNAME:$USER_PASSWORD -H "Content-type: application/json" -X POST -d "{\"provisionID\":\"$PROVISION_ID\",\"managerType\":\"swarm\",\"configurationID\":\"$CONFIGURATION_ID\"}" $HOST/drip-api/user/v1.0/deployer/deploy`
```

Check if deployment has errors:
```
curl -k -u $USER_USERNAME:$USER_PASSWORD $HOST/drip-api/user/v1.0/deployer/$DEPLOY_ID | jq -r .managerInfo.services_info | jq '.[] | select(.error!="")'
```

### Redeploy existing application
To restart or update running services run:
```
curl -k -u $USER_USERNAME:$USER_PASSWORD -H "Content-type: application/json" -X POST -d "{\"id\":\"$DEPLOY_ID\",\"provisionID\":\"$PROVISION_ID\",\"managerType\":\"swarm\",\"configurationID\":\"$CONFIGURATION_ID\"}" $HOST/drip-api/user/v1.0/deployer/deploy
```

To get existing IDs you can run:
```
curl -k -u $USER_USERNAME:$USER_PASSWORD $HOST/drip-api/user/v1.0/deployer/ids
```


## Execute Ansible configuration:
```
DEPLOY_ID=`curl -k -u $USER_USERNAME:$USER_PASSWORD -H "Content-type: application/json" -X POST -d "{\"provisionID\":\"$PROVISION_ID\",\"managerType\":\"ansible\",\"configurationID\":\"$CONFIGURATION_ID\"}" $HOST/drip-api/user/v1.0/deployer/deploy`
```
Check output:
```
while IFS="=" read -r key value; do ANSIBLE_OUT[$key]="$value"; done < <(curl -k -u $USER_USERNAME:$USER_PASSWORD -X GET $HOST/drip-api/user/v1.0/deployer/$DEPLOY_ID | jq .ansibleOutputList | jq -r "to_entries|map(\"\(.key)=\(.value)\")|.[]")
for key in "${!ANSIBLE_OUT[@]}"; do curl -k -u $USER_USERNAME:$USER_PASSWORD $HOST/drip-api/user/v1.0/deployer/ansible/${ANSIBLE_OUT[$key]} 2>/dev/null | jq .result; done

```

### Documentation
* https://qcapi-drip.github.io/DRIP-integration/resource_DeployController.html#resource_DeployController_deploy_POST

***
