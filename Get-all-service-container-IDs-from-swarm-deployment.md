## Get all service container ids from swarm manager
Get all service names deployed on swarm 
```
curl -k -u $USER_USERNAME:$USER_PASSWORD $HOST/drip-api/user/v1.0/deployer/$DEPLOY_ID/service_names/ | jq .
```

Select the service name. e.g. `SERVICE_NAME=5a184c5106009de6b4d49271_worker`
```
curl -k -u $USER_USERNAME:$USER_PASSWORD $HOST/drip-api/user/v1.0/deployer/$DEPLOY_ID/container_status/?service_name=$SERVICE_NAME | jq . 
```
Output would look like this:
```JSON
{
  "Timestamp": "2017-11-24T16:48:57.825825406Z",
  "State": "running",
  "ContainerStatus": {
    "PID": 13603,
    "ContainerID": "f3ad09bf86b56ffde1836a657c7d46dbc971a31a5fe73e9d080c21172e99f445"
  },
  "Message": "started",
  "PortStatus": {}
}
```

## Documentation
* hhttps://qcapi-drip.github.io/DRIP-integration/resource_DeployController.html#resource_DeployController_get_GET

***