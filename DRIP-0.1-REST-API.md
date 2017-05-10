This is a step by step guide on how to use drip in order to deploy a kubernets cluster. 

The the most calls on drip result in a response of an ID. Using this ID a user can request to get the object represented by that ID. 

## 1. Register a new user:
```
curl -k -u $ADMIN_USERNAME:$ADMIN_PASSWORD -H "Content-type: application/json" -X POST -d "{\"password\" : \"$USER_PASSWORD\",  \"username\" : \"$USER_USERNAME\",  \"accountNonExpired\" : true,  \"accountNonLocked\" : true,  \"credentialsNonExpired\" : true,  \"enabled\" : true,  \"roles\" : [\"USER\"]}" https://$HOST/drip-api/manager/v1.0/user/register 
```
### Documentation: 
https://qcapi-drip.github.io/DRIP-integradation/resource_UserController.html#resource_UserController_register_POST 
https://qcapi-drip.github.io/DRIP-integradation/json_User.html

## 2. Upload cloud credentials
```
curl -k -u $USER_USERNAME:$USER_PASSWORD -H "Content-type: application/json" -X POST -d "{\"secretKey\": \"$CLOUD_KEY\",\"accessKeyId\": \"$CLOUD_KEY_ID\",\"cloudProviderName\":\"$CLOUD_PROVIDER\"}"  https://$HOST/drip-api/user/v1.0/credentials/cloud/
```
### Documentation: 
https://qcapi-drip.github.io/DRIP-integradation/resource_CloudCredentialsController.html#resource_CloudCredentialsController_postCredentials_POST
https://qcapi-drip.github.io/DRIP-integradation/json_CloudCredentials.html


## 3. Upload a TOSCA description 
```
```

