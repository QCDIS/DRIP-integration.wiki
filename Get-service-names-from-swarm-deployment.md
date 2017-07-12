## 1 Get the configuration ID:
```
CONFIGURATION_ID=`curl -k -u $USER_USERNAME:$USER_PASSWORD $HOST/drip-api/user/v1.0/deployer/$DEPLOY_ID | jq -r .configurationID`
```

## 2 Get the service names from the configuration (docker-composer)
```
curl -k -u $USER_USERNAME:$USER_PASSWORD $HOST/drip-api/user/v1.0/deployer/configuration/$CONFIGURATION_ID/?format=json | jq .services | jq 'keys'

```

## Documentation
* https://qcapi-drip.github.io/DRIP-integradation/resource_DeployController.html#resource_DeployController_delete_DELETE
* https://qcapi-drip.github.io/DRIP-integradation/resource_ConfigurationController.html#resource_ConfigurationController_get_GET

***
