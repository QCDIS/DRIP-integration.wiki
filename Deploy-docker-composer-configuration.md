## 1 Deploy swarm cluster with docker composer configuration:

This will both deploy swarm on all VMs described in the deployment description (see [here](https://qcapi-drip.github.io/DRIP-integradation/resource_DeployController.html#resource_DeployController_getIds_GET) and [here](https://qcapi-drip.github.io/DRIP-integradation/resource_DeployController.html#resource_DeployController_delete_DELETE) on how to get stored deployments)


```
DEPLOY_CONF_ID=`curl -k -u $USER_USERNAME:$USER_PASSWORD -H "Content-type: application/json" -X POST -d "{\"provisionID\":\"$PROVISION_ID\",\"managerType\":\"swarm\",\"configurationID\":\"$CONFIGURATION_ID\"}" $HOST/drip-api/user/v1.0/deployer/deploy`
```

### Documentation
* https://qcapi-drip.github.io/DRIP-integradation/resource_DeployController.html#resource_DeployController_deploy_POST

***
