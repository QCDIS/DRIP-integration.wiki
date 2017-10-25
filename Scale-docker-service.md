## 1 Send scale request:
Set the service name and number of instances e.g.:
SERVICE_NAME=worker
NUM_OF_INSTANCES=4


```
curl -k -u $USER_USERNAME:$USER_PASSWORD -H "Content-type: application/json" -X POST -d "{\"scaleTargetID\": \"$DEPLOY_ID\",\"scaleTargetName\": \"$SERVICE_NAME\",\"numOfInstances\":\"$NUM_OF_INSTANCES\"}" $HOST/drip-api/user/v1.0/deployer/scale/
```

Check the scaled services:
```
curl -k -u $USER_USERNAME:$USER_PASSWORD $HOST/drip-api/user/v1.0/deployer/$DEPLOY_ID | jq -r .managerInfo.services_info
```

Note the service name can be retrieved with this call:  
```
curl -k -u $USER_USERNAME:$USER_PASSWORD $HOST/drip-api/user/v1.0/deployer/configuration/$CONFIGURATION_ID/?format=json | jq .services | jq 'keys'
```

### Documentation
* https://qcapi-drip.github.io/DRIP-integration/resource_DeployController.html#resource_DeployController_scaleDeployment_POST