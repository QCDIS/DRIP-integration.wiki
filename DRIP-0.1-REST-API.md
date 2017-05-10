This is a step by step guide on how to use drip in order to deploy a kubernets cluster. 

The the most calls on drip result in a response of an ID. Using this ID a user can request to get the object represented by that ID. 

Register a new user (https://qcapi-drip.github.io/DRIP-integradation/resource_UserController.html#resource_UserController_register_POST, https://qcapi-drip.github.io/DRIP-integradation/json_User.html):
```
curl -k -u $ADMIN_USERNAME:$ADMIN_PASSWORD -H "Content-type: application/json" -X POST -d "{\"password\" : \"$USER_PASSWORD\",  \"username\" : \"user\",  \"accountNonExpired\" : true,  \"accountNonLocked\" : true,  \"credentialsNonExpired\" : true,  \"enabled\" : true,  \"roles\" : [\"USER\"]}" https://$HOST/drip-api/manager/v1.0/user/register 
```


