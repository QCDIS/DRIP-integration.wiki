## 1 Send scale request:
```
curl -k -u $USER_USERNAME:$USER_PASSWORD -H "Content-type: application/json" -X POST -d "{\"scaleTargetID\": \"$DEPLOY_ID\",\"scaleTargetName\": \"$SERVICE_NAME\",\"numOfInstances\":\"$NUM_OF_INSTANCES\"}" $HOST/drip-api/user/v1.0/deployer/scale/
```
### Documentation
* https://qcapi-drip.github.io/DRIP-integradation/resource_DeployController.html#resource_DeployController_scaleDeployment_POST