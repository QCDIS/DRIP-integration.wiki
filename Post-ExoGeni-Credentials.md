The variables are: 
```
ALIAS=geni
CLOUD_PROVIDER=exogeni
KEYSTORE=`base64 -w 0 ~/.ssl/user.jks`
KEY_PASSWORD=<THE_KEYSTORE_PASSWORD>
```
```
CLOUD_CREDENTIAL_ID=`curl -k -u $USER_USERNAME:$USER_PASSWORD -H "Content-type: application/json" -X POST -d "{  \"secretKey\" : \"$KEY_PASSWORD\", \"cloudProviderName\" : \"exogeni\", \"accessKeyId\" : \"$ALIAS\", \"attributes\" : {\"keystore\" : \"$KEYSTORE\"}}"  $HOST/drip-api/user/v1.0/credentials/cloud/`
```