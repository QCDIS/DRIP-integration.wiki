## 1 Upload VirtualBox Credentials
VirtualBox dosen't need credantials but to provision it is nessesary to provide a cloud credential ID. So the vaiabls can be set to : 
```
CLOUD_KEY=1
CLOUD_KEY_ID=1
CLOUD_PROVIDER=vb
```
```
CLOUD_CREDENTIAL_ID=`curl -k -u $USER_USERNAME:$USER_PASSWORD -H "Content-type: application/json" -X POST -d "{\"secretKey\": \"$CLOUD_KEY\",\"accessKeyId\": \"$CLOUD_KEY_ID\",\"cloudProviderName\":\"$CLOUD_PROVIDER\"}"  $HOST/drip-api/user/v1.0/credentials/cloud/`
```

## Documentation: 
* https://qcapi-drip.github.io/DRIP-integration/resource_CloudCredentialsController.html#resource_CloudCredentialsController_postCredentials_POST
* https://qcapi-drip.github.io/DRIP-integration/json_CloudCredentials.html