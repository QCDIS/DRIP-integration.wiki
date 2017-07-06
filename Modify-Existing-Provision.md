1. Download the existing provision description
```
curl -k -u $USER_USERNAME:$USER_PASSWORD $HOST/drip-api/user/v1.0/provisioner/$PROVISION_ID > provision.json
```
2. Modify the json file and post it:
```
curl -k -u $USER_USERNAME:$USER_PASSWORD -X POST -H "Content-type: application/json" -d @provision.json $HOST/drip-api/user/v1.0/provisioner/post/provision
```