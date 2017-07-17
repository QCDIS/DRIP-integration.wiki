
## 1. Download provision description 

```
curl -k -u $USER_USERNAME:$USER_PASSWORD $HOST/drip-api/user/v1.0/provisioner/$PROVISION_ID > provision.json
```

## 2. Modify it and post it back:
Note! You can't change any information in `keyValue` field. You may only change the `role` in `deployParameters`
```
curl -k -u $USER_USERNAME:$USER_PASSWORD -X POST -H "Content-type: application/json" -d @provision.json $HOST/drip-api/user/v1.0/provisioner/post/provision
```