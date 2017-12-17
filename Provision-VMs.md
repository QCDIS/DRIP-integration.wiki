## 1 Provision Resources (It may take some time):
See [[DRIP 0.2 Recipes]] on how to post cloud credentials and a plan
```
PROVISION_ID=`curl -k -u $USER_USERNAME:$USER_PASSWORD -H "Content-type: application/json" -X POST -d "{\"cloudCredentialsIDs\":[\"$CLOUD_CREDENTIAL_ID\"],\"planID\": \"$PLAN_ID\"}" $HOST/drip-api/user/v1.0/provisioner/provision`
```

Inspect the provision details:

```
curl -k -u $USER_USERNAME:$USER_PASSWORD -X GET $HOST/drip-api/user/v1.0/provisioner/$PROVISION_ID | jq .
```
### Documentation
* https://qcapi-drip.github.io/DRIP-integration/resource_ProvisionController.html#resource_ProvisionController_provision_POST
* https://qcapi-drip.github.io/DRIP-integration/json_ProvisionRequest.html
***