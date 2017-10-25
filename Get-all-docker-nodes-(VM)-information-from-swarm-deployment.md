## 1 Get the node information from swarm manager
```
curl -k -u $USER_USERNAME:$USER_PASSWORD $HOST/drip-api/user/v1.0/deployer/$DEPLOY_ID | jq -r .managerInfo.nodes_info
```

## Documentation
* hhttps://qcapi-drip.github.io/DRIP-integration/resource_DeployController.html#resource_DeployController_get_GET

***
