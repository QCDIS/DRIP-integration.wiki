## 1 Get the service names from configuration
```
curl -k -u $USER_USERNAME:$USER_PASSWORD $HOST/drip-api/user/v1.0/deployer/configuration/$CONFIGURATION_ID/?format=json | jq .services | jq 'keys'
```

## Documentation
* https://qcapi-drip.github.io/DRIP-integration/resource_ConfigurationController.html#resource_ConfigurationController_get_GET

***
