## Deploy swarm cluster with docker composer configuration:

This will deploy swarm on all VMs described in the deployment description (see [here](https://qcapi-drip.github.io/DRIP-integration/resource_DeployController.html#resource_DeployController_getIds_GET) and [here](https://qcapi-drip.github.io/DRIP-integration/resource_DeployController.html#resource_DeployController_delete_DELETE) on how to get stored deployments)


```
DEPLOY_ID=`curl -k -u $USER_USERNAME:$USER_PASSWORD -H "Content-type: application/json" -X POST -d "{\"provisionID\":\"$PROVISION_ID\",\"managerType\":\"swarm\",\"configurationID\":\"$CONFIGURATION_ID\"}" $HOST/drip-api/user/v1.0/deployer/deploy`
```

Check if deployment has errors:
```
curl -k -u $USER_USERNAME:$USER_PASSWORD $HOST/drip-api/user/v1.0/deployer/$DEPLOY_ID | jq -r .managerInfo.services_info | jq '.[] | select(.error!="")'
```


## Execute Ansible configuration:
```
DEPLOY_ID=`curl -k -u $USER_USERNAME:$USER_PASSWORD -H "Content-type: application/json" -X POST -d "{\"provisionID\":\"$PROVISION_ID\",\"managerType\":\"ansible\",\"configurationID\":\"$CONFIGURATION_ID\"}" $HOST/drip-api/user/v1.0/deployer/deploy`
```


### Documentation
* https://qcapi-drip.github.io/DRIP-integration/resource_DeployController.html#resource_DeployController_deploy_POST

***
