## Get all service container ids from swarm manager
Get all service names deployed on swarm 
```
curl -k -u $USER_USERNAME:$USER_PASSWORD $HOST/drip-api/user/v1.0/deployer/$DEPLOY_ID/service_names/ | jq .
```

Select the service name. e.g. `SERVICE_NAME=5a184c5106009de6b4d49271_worker`
```
curl -k -u $USER_USERNAME:$USER_PASSWORD $HOST/drip-api/user/v1.0/deployer/$DEPLOY_ID/container_status/?service_name=$SERVICE_NAME | jq . 
```

## Documentation
* hhttps://qcapi-drip.github.io/DRIP-integration/resource_DeployController.html#resource_DeployController_get_GET

***