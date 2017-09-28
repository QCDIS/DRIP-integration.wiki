This is a step by step guide on how to use drip in order to deploy a kubernets cluster. 

The the most calls on drip result in a response of an ID. Using this ID a user can request to get the object represented by that ID. 

## 1. Register a new user:
```
curl -k -u $ADMIN_USERNAME:$ADMIN_PASSWORD -H "Content-type: application/json" -X POST -d "{\"password\" : \"$USER_PASSWORD\",  \"username\" : \"$USER_USERNAME\",  \"accountNonExpired\" : true,  \"accountNonLocked\" : true,  \"credentialsNonExpired\" : true,  \"enabled\" : true,  \"roles\" : [\"USER\"]}" https://$HOST/drip-api/manager/v1.0/user/register 
```
### Documentation: 
* https://qcapi-drip.github.io/DRIP-integradation/resource_UserController.html#resource_UserController_register_POST 
* https://qcapi-drip.github.io/DRIP-integradation/json_User.html

## 2. Upload cloud credentials
```
curl -k -u $USER_USERNAME:$USER_PASSWORD -H "Content-type: application/json" -X POST -d "{\"secretKey\": \"$CLOUD_KEY\",\"accessKeyId\": \"$CLOUD_KEY_ID\",\"cloudProviderName\":\"$CLOUD_PROVIDER\"}"  https://$HOST/drip-api/user/v1.0/credentials/cloud/
```
You can see the [EGI](https://github.com/QCAPI-DRIP/DRIP-integration/wiki/Post-EGI-FedCloud-Credentials) or the [EC2](https://github.com/QCAPI-DRIP/DRIP-integration/wiki/Post-Amazon-Credentials) examples

### Documentation: 
* https://qcapi-drip.github.io/DRIP-integradation/resource_CloudCredentialsController.html#resource_CloudCredentialsController_postCredentials_POST
* https://qcapi-drip.github.io/DRIP-integradation/json_CloudCredentials.html


## 3. Post a TOSCA description:
```
curl https://raw.githubusercontent.com/QCAPI-DRIP/DRIP-integradation/master/tosca/mog.yml -o mog.yml
TOSCA_ID=`curl -k -u $USER_USERNAME:$USER_PASSWORD -X POST -H "Content-type: text/plain" --data-binary @mog.yml  $HOST/drip-api/user/v1.0/tosca/post`
```
### Documentation: 
* https://qcapi-drip.github.io/DRIP-integradation/resource_ToscaController.html#resource_ToscaController_post_POST

## 4. Get Plan
### 4.1 Get the ids of the uploaded TOSCA descriptions:
```
curl -k -u $USER_USERNAME:$USER_PASSWORD $HOST/drip-api/user/v1.0/tosca/ids
```
#### Documentation
* https://qcapi-drip.github.io/DRIP-integradation/resource_ToscaController.html#resource_ToscaController_getIds_GET
***
### 4.2 Inspect TOSCA: 
```
curl -k -u $USER_USERNAME:$USER_PASSWORD $HOST/drip-api/user/v1.0/tosca/$TOSCA_ID/?format=yml
```
#### Documentation
* https://qcapi-drip.github.io/DRIP-integradation/resource_ToscaController.html#resource_ToscaController_get_GET
***
### 4.3 Get plan:
```
PLAN_ID=`curl -k -u $USER_USERNAME:$USER_PASSWORD $HOST/drip-api/user/v1.0/planner/plan/$TOSCA_ID`
```
#### Documentation
https://qcapi-drip.github.io/DRIP-integradation/resource_PlannerController.html#resource_PlannerController_plan_GET


## 5. Provision Resources:

### 5.1 Get the ids of the uploaded plan descriptions:
```
curl -k -u $USER_USERNAME:$USER_PASSWORD $HOST/drip-api/user/v1.0/planner/ids
```
#### Documentation
* https://qcapi-drip.github.io/DRIP-integradation/resource_PlannerController.html#resource_PlannerController_getIds_GET
***
### 5.2 Inspect plan: 
```
curl -k -u $USER_USERNAME:$USER_PASSWORD $HOST/drip-api/user/v1.0/planner/$PLAN_ID/?format=yml
```
#### Documentation
* https://qcapi-drip.github.io/DRIP-integradation/resource_PlannerController.html#resource_PlannerController_get_GET
***
### 5.3 Get the ids of the cloud credentials:
```
curl -k -u $USER_USERNAME:$USER_PASSWORD $HOST/drip-api/user/v1.0/credentials/cloud/ids
```
#### Documentation
* https://qcapi-drip.github.io/DRIP-integradation/resource_CloudCredentialsController.html#resource_CloudCredentialsController_getIds_GET

***
### 5.4 Inspect cloud credentials: 
```
curl -k -u $USER_USERNAME:$USER_PASSWORD $HOST/drip-api/user/v1.0/credentials/cloud/$CLOUD_CREDENTIAL_ID
```
#### Documentation
* https://qcapi-drip.github.io/DRIP-integradation/resource_CloudCredentialsController.html#resource_CloudCredentialsController_get_GET

***
### 5.5 Provision Resources (It may take some time): 
```
PROVISION_ID=`curl -k -u $USER_USERNAME:$USER_PASSWORD -H "Content-type: application/json" -X POST -d "{\"cloudCredentialsIDs\":[\"$CLOUD_CREDENTIAL_ID\"],\"planID\": \"$PLAN_ID\"}" $HOST/drip-api/user/v1.0/provisioner/provision`
```
#### Documentation
* https://qcapi-drip.github.io/DRIP-integradation/resource_ProvisionController.html#resource_ProvisionController_provision_POST
* https://qcapi-drip.github.io/DRIP-integradation/json_ProvisionRequest.html

***

### 5.6 Make sure that the provision is done correctly. Check the ProvisionResponse: 
```
curl -k -u $USER_USERNAME:$USER_PASSWORD $HOST/drip-api/user/v1.0/provisioner/$PROVISION_ID
```
In ``deployParameters`` check the fields ``ip`` are not null
#### Documentation
* https://qcapi-drip.github.io/DRIP-integradation/resource_ProvisionController.html#resource_ProvisionController_get_GET
* https://qcapi-drip.github.io/DRIP-integradation/json_ProvisionResponse.html

***

### 5.7 If the fields ``ip`` are null delete and provision for new resources: 
```
curl -k -u $USER_USERNAME:$USER_PASSWORD -X DELETE $HOST/drip-api/user/v1.0/provisioner/$PROVISION_ID
```
#### Documentation
* https://qcapi-drip.github.io/DRIP-integradation/resource_ProvisionController.html#resource_ProvisionController_delete_DELETE

## 6. Deploy software :

### 6.2 Get the ids of the provisioned resources:
```
curl -k -u $USER_USERNAME:$USER_PASSWORD $HOST/drip-api/user/v1.0/provisioner/ids
```
#### Documentation
* https://qcapi-drip.github.io/DRIP-integradation/resource_ProvisionController.html#resource_ProvisionController_getIds_GET
***
### 6.3 Deploy kubernetes cluster (it may take some time):
```
curl -k -u $USER_USERNAME:$USER_PASSWORD -H "Content-type: application/json" -X POST -d "{\"provisionID\":\"$PROVISION_ID\",\"managerType\":\"kubernetes\"}" $HOST/drip-api/user/v1.0/deployer/deploy
```
#### Documentation
* https://qcapi-drip.github.io/DRIP-integradation/resource_DeployController.html#resource_DeployController_deploy_POST
* https://qcapi-drip.github.io/DRIP-integradation/json_DeployRequest.html
***

### 6.4 Deploy swarm cluster (it may take some time):
```
curl -k -u $USER_USERNAME:$USER_PASSWORD -H "Content-type: application/json" -X POST -d "{\"provisionID\":\"$PROVISION_ID\",\"managerType\":\"swarm\"}" $HOST/drip-api/user/v1.0/deployer/deploy
```
Check deployment output 
```
curl -k -u $USER_USERNAME:$USER_PASSWORD $HOST/drip-api/user/v1.0/deployer/$DEPLOY_ID
```
To log in to the master node get the ssh key pairs:
```
curl -k -u $USER_USERNAME:$USER_PASSWORD $HOST/drip-api/user/v1.0/provisioner/$PROVISION_ID | jq .deployerKeyPairIDs
```

```
curl -k -u $USER_USERNAME:$USER_PASSWORD $HOST/drip-api/user/v1.0/keys/$KEY_ID 
```
Save the key pair:

```
curl -k -u $USER_USERNAME:$USER_PASSWORD $HOST/drip-api/user/v1.0/keys/$KEY_ID | jq -r .privateKey.key > id_rsa
```
Change the key permission:
```
chmod 700 id_rsa
```

Get the master IP:
```
curl -k -u $USER_USERNAME:$USER_PASSWORD $HOST/drip-api/user/v1.0/provisioner/$PROVISION_ID | jq -r .deployParameters[0].ip
```

Log in the master to the composer deployment web GUI at: http://$MASTER:8888/

***
#### Documentation
* https://qcapi-drip.github.io/DRIP-integradation/resource_DeployController.html#resource_DeployController_deploy_POST
* https://qcapi-drip.github.io/DRIP-integradation/resource_DeployController.html#resource_DeployController_delete_DELETE

### 6.5 Get ansible output:
```
curl -k -u $USER_USERNAME:$USER_PASSWORD $HOST/drip-api/user/v1.0/deployer/ansible/$ANSIBLE_ID
```
#### Documentation
https://qcapi-drip.github.io/DRIP-integradation/resource_AnsibleOutputController.html#resource_AnsibleOutputController_getIds_GET

