## Log in to the swarm master node

### 1. Get the ssh key pairs:
```
 KEY_ID=`curl -k -u $USER_USERNAME:$USER_PASSWORD $HOST/drip-api/user/v1.0/provisioner/$PROVISION_ID | jq -r .deployerKeyPairIDs[0]`
```

### 2. Save the private key :
```
curl -k -u $USER_USERNAME:$USER_PASSWORD $HOST/drip-api/user/v1.0/keys/$KEY_ID | jq -r .privateKey.key > id_rsa
```
### 3. Change the key permission:
```
chmod 700 id_rsa
```

### 4. Get the master IP:
```
MASTER_IP=`curl -k -u $USER_USERNAME:$USER_PASSWORD $HOST/drip-api/user/v1.0/provisioner/$PROVISION_ID | jq -r .deployParameters | jq '.[] | select(.role=="master")' | jq -r .ip`
```

### 5. Get the username:
```
USERNAME=`curl -k -u $USER_USERNAME:$USER_PASSWORD $HOST/drip-api/user/v1.0/provisioner/$PROVISION_ID | jq -r .deployParameters | jq '.[] | select(.role=="master")' | jq -r .user`
```

### 6. ssh in the vm:
```
ssh $USERNAME@$MASTER_IP -i id_rsa
```

