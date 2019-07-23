## Register new user

```
USER_ID=`curl -k -u $ADMIN_USERNAME:$ADMIN_PASSWORD -H "Content-type: application/json" -X POST -d "{\"password\" : \"$PASSWORD\", \"username\" : \"$USERNAME\", \"accountNonExpired\" : true, \"accountNonLocked\" : true, \"credentialsNonExpired\" : true, \"enabled\" : true, \"roles\" : [ \"[\\\"USER\\\"]\"] }" $HOST/drip-api/manager/v1.0/user/register`
```

## Documentation: 
* https://qcapi-drip.github.io/DRIP-integration/resource_UserController.html#resource_UserController_register_POST
