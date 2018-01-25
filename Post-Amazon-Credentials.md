## 1 Upload ec2 Credentials
```
CLOUD_CREDENTIAL_ID=`curl -k -u $USER_USERNAME:$USER_PASSWORD -H "Content-type: application/json" -X POST -d "{\"secretKey\": \"$CLOUD_KEY\",\"accessKeyId\": \"$CLOUD_KEY_ID\",\"cloudProviderName\":\"$CLOUD_PROVIDER\"}"  $HOST/drip-api/user/v1.0/credentials/cloud/`
```
Here `CLOUD_KEY` is the `AWSSecretKey` the `CLOUD_KEY_ID` is the `AWSAccessKeyId` and the `CLOUD_PROVIDER` should be set to `ec2`

## Documentation: 
* https://qcapi-drip.github.io/DRIP-integration/resource_CloudCredentialsController.html#resource_CloudCredentialsController_postCredentials_POST
* https://qcapi-drip.github.io/DRIP-integration/json_CloudCredentials.html