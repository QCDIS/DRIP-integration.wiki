## 1. Send scale request:
```
curl -k -u $USER_USERNAME:$USER_PASSWORD -H "Content-type: application/json" -X POST -d "{\"scaleTargetID\": \"$PROVISION_ID\",\"scaleTargetName\": \"$TOPOLOGY_NAME\",\"numOfInstances\":\"$NUM_OF_INSTANCES\"}" $HOST/drip-api/user/v1.0/provisioner/scale
```

## 2. Inspect scaled provision:
```
curl -k -u $USER_USERNAME:$USER_PASSWORD $HOST/drip-api/user/v1.0/provisioner/$PROVISION_ID
```

### Documentation
* https://qcapi-drip.github.io/DRIP-integradation/resource_ProvisionController.html#resource_ProvisionController_scaleDeployment_POST

***

