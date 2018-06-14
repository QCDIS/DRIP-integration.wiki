## 1 Using MyProxy 
```
CLOUD_CREDENTIAL_ID=`curl -k -u $USER_USERNAME:$USER_PASSWORD -H "Content-type: application/json" -X POST -d "    {\"secretKey\": \"$MY_PROXY_PASSWORD\",\"accessKeyId\": \"$MY_PROXY_USERNAME\",\"cloudProviderName\":\"$CLOUD_PROVIDER\",\"attributes\":{\"voNames\": \"$VO_NAMES\",\"myProxyEndpoint\": \"$MY_PROXY_ENDPOINT\"}}" $HOST/drip-api/user/v1.0/credentials/cloud/`
```
The `VO_NAMES` should be comma-separated values e.g. "voNames":"vo1,vo2,vo3"

## 2 Using a proxy file:
```
voms-proxy-init --voms fedcloud.egi.eu --rfc
cat /tmp/x509up_u1000 |  sed ':a;N;$!ba;s/\n/\\n/g' > tmp_proxy
PROXY=`cat tmp_proxy`
CLOUD_PROVIDER=egi
CLOUD_CREDENTIAL_ID=`curl -k -u $USER_USERNAME:$USER_PASSWORD -H "Content-type: application/json" -X POST -d "    {\"secretKey\": \"$PROXY\",\"accessKeyId\": \"$MY_PROXY_USERNAME\",\"cloudProviderName\":\"$CLOUD_PROVIDER\"}" $HOST/drip-api/user/v1.0/credentials/cloud/`
```


### 2.1 Update proxy to existing Credentials
## Via posting the proxy
Get cloudCredentialsID from provision:
```
CLOUD_CREDENTIAL_ID=`curl -k -u $USER_USERNAME:$USER_PASSWORD $HOST/drip-api/user/v1.0/provisioner/$PROVISION_ID | jq -r .cloudCredentialsIDs[0]`
```
Update the proxy certificate:
```
voms-proxy-init --voms fedcloud.egi.eu --rfc
cat /tmp/x509up_u1000 |  sed ':a;N;$!ba;s/\n/\\n/g' > tmp_proxy
PROXY=`cat tmp_proxy`
```
Set the cloud provider:
```
CLOUD_PROVIDER=egi
```

Update credentials:
```
curl -k -u $USER_USERNAME:$USER_PASSWORD -H "Content-type: application/json" -X POST -d " {\"id\":\"$CLOUD_CREDENTIAL_ID\", \"secretKey\": \"$PROXY\",\"accessKeyId\": \"$MY_PROXY_USERNAME\",\"cloudProviderName\":\"$CLOUD_PROVIDER\"}" $HOST/drip-api/user/v1.0/credentials/cloud/
```

## Via uploading the proxy file 
Get cloudCredentialsID from provision:
```
CLOUD_CREDENTIAL_ID=`curl -k -u $USER_USERNAME:$USER_PASSWORD $HOST/drip-api/user/v1.0/provisioner/$PROVISION_ID | jq -r .cloudCredentialsIDs[0]`
```
```
curl -k -u $USER_USERNAME:$USER_PASSWORD -F file=@/tmp/x509up_u1000  $HOST/drip-api/user/v1.0/credentials/cloud/upload/$CLOUD_CREDENTIAL_ID
```

## Documentation: 
* https://qcapi-drip.github.io/DRIP-integration/resource_CloudCredentialsController.html#resource_CloudCredentialsController_postCredentials_POST
* https://qcapi-drip.github.io/DRIP-integration/json_CloudCredentials.html