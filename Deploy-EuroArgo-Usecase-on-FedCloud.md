## 1. Post top level plan:
```
curl https://raw.githubusercontent.com/QCAPI-DRIP/DRIP-integradation/master/plans/egi-level-0.yml -o egi-level-0.yml
PLAN_ID=`curl -k -u $USER_USERNAME:$USER_PASSWORD -X POST -H "Content-type: text/plain" --data-binary @egi-level-0.yml $HOST/drip-api/user/v1.0/planner/post/egi-level-0`
```
### Documentation
https://qcapi-drip.github.io/DRIP-integradation/resource_PlannerController.html#resource_PlannerController_postTop_POST

***
 

## 2. Post lower level plan:
```
curl https://raw.githubusercontent.com/QCAPI-DRIP/DRIP-integradation/master/plans/egi-level-1.yml -o egi-level-1.yml
curl -k -u $USER_USERNAME:$USER_PASSWORD -X POST -H "Content-type: text/plain" --data-binary @egi-level-1.yml $HOST/drip-api/user/v1.0/planner/post/1/egi-level-1/$PLAN_ID
```
### Documentation
https://qcapi-drip.github.io/DRIP-integradation/resource_PlannerController.html#resource_PlannerController_postLow_POST
***


3. Inspect uploaded plan:
```
curl -k -u $USER_USERNAME:$USER_PASSWORD -X GET $HOST/drip-api/user/v1.0/planner/$PLAN_ID/?format=yml
```
### Documentation
https://qcapi-drip.github.io/DRIP-integradation/resource_PlannerController.html#resource_PlannerController_get_GET

***


## 4. Upload cloud credentials
### 4.1 Using MyProxy 
```
CLOUD_CREDENTIAL_ID=`curl -k -u $USER_USERNAME:$USER_PASSWORD -H "Content-type: application/json" -X POST -d "    {\"secretKey\": \"$MY_PROXY_PASSWORD\",\"accessKeyId\": \"$MY_PROXY_USERNAME\",\"cloudProviderName\":\"$CLOUD_PROVIDER\",\"attributes\":{\"voNames\": \"$VO_NAMES\",\"myProxyEndpoint\": \"$MY_PROXY_ENDPOINT\"}}" $HOST/drip-api/user/v1.0/credentials/cloud/`
```
The `VO_NAMES` should be comma-separated values e.g. "voNames":"vo1,vo2,vo3"

### 4.1 Using a proxy file:
```
cat /tmp/x509up_u1000 |  sed ':a;N;$!ba;s/\n/\\n/g' > tmp
PROXY=`cat tmp`
CLOUD_CREDENTIAL_ID=`curl -k -u $USER_USERNAME:$USER_PASSWORD -H "Content-type: application/json" -X POST -d "    {\"secretKey\": \"$PROXY\",\"accessKeyId\": \"$MY_PROXY_USERNAME\",\"cloudProviderName\":\"$CLOUD_PROVIDER\",\"attributes\":{\"voNames\": \"$VO_NAMES\",\"myProxyEndpoint\": \"$MY_PROXY_ENDPOINT\"}}" $HOST/drip-api/user/v1.0/credentials/cloud/`
```

### Documentation: 
* https://qcapi-drip.github.io/DRIP-integradation/resource_CloudCredentialsController.html#resource_CloudCredentialsController_postCredentials_POST
* https://qcapi-drip.github.io/DRIP-integradation/json_CloudCredentials.html


## 5 Provision Resources (It may take some time): 
```
PROVISION_ID=`curl -k -u $USER_USERNAME:$USER_PASSWORD -H "Content-type: application/json" -X POST -d "{\"cloudCredentialsIDs\":[\"$CLOUD_CREDENTIAL_ID\"],\"planID\": \"$PLAN_ID\"}" $HOST/drip-api/user/v1.0/provisioner/provision`
```
### Documentation
* https://qcapi-drip.github.io/DRIP-integradation/resource_ProvisionController.html#resource_ProvisionController_provision_POST
* https://qcapi-drip.github.io/DRIP-integradation/json_ProvisionRequest.html
***

## 6 Deploy ansible (it may take some time):
### 6.1 Post prerequisites playbook:
```
curl https://raw.githubusercontent.com/QCAPI-DRIP/DRIP-integradation/master/playbooks/euroArgo_conf_playbook.yml -o euroArgo_conf_playbook.yml

CONFIGURATION_ID=`curl -k -u $USER_USERNAME:$USER_PASSWORD -X POST -H "Content-type: text/plain" --data-binary @euroArgo_conf_playbook.yml $HOST/drip-api/user/v1.0/deployer/configuration/post`
```
***
### 6.2 Run prerequisites playbook:
```
DEPLOY_CONF_ID=`curl -k -u $USER_USERNAME:$USER_PASSWORD -H "Content-type: application/json" -X POST -d "{\"provisionID\":\"$PROVISION_ID\",\"managerType\":\"ansible\",\"configurationID\":\"$CONFIGURATION_ID\"}" $HOST/drip-api/user/v1.0/deployer/deploy`
```
#### Documentation
* https://qcapi-drip.github.io/DRIP-integradation/resource_ConfigurationController.html#resource_ConfigurationController_post_POST
* https://qcapi-drip.github.io/DRIP-integradation/resource_DeployController.html#resource_DeployController_deploy_POST
* https://qcapi-drip.github.io/DRIP-integradation/json_DeployRequest.html
***

### 6.2 Get deployment output:
```
declare -A ANSIBLE_OUT
while IFS="=" read -r key value; do ANSIBLE_OUT[$key]="$value"; done < <(curl -k -u $USER_USERNAME:$USER_PASSWORD -X GET $HOST/drip-api/user/v1.0/deployer/$DEPLOY_CONF_ID | jq .ansibleOutputList | jq -r "to_entries|map(\"\(.key)=\(.value)\")|.[]")
for key in "${!ANSIBLE_OUT[@]}"; do  curl -k -u $USER_USERNAME:$USER_PASSWORD $HOST/drip-api/user/v1.0/deployer/ansible/${ANSIBLE_OUT[$key]} 2>/dev/null | jq .result; done
```
### 6.3 Post exec playbook:
```
curl https://raw.githubusercontent.com/QCAPI-DRIP/DRIP-integradation/master/playbooks/euroago_run.yml -o euroago_run.yml
CONFIGURATION_EXEC_ID=`curl -k -u $USER_USERNAME:$USER_PASSWORD -X POST -H "Content-type: text/plain" --data-binary @euroago_run.yml $HOST/drip-api/user/v1.0/deployer/configuration/post`
```
***
### 6.4 Run exec playbook:
```
DEPLOY_EXEC_ID=`curl -k -u $USER_USERNAME:$USER_PASSWORD -H "Content-type: application/json" -X POST -d "{\"provisionID\":\"$PROVISION_ID\",\"managerType\":\"ansible\",\"configurationID\":\"$CONFIGURATION_EXEC_ID\"}" $HOST/drip-api/user/v1.0/deployer/deploy`
```

### 6.2 Get exec output:
```
declare -A ANSIBLE_OUT
while IFS="=" read -r key value; do ANSIBLE_OUT[$key]="$value"; done < <(curl -k -u $USER_USERNAME:$USER_PASSWORD -X GET $HOST/drip-api/user/v1.0/deployer/$DEPLOY_EXEC_ID | jq .ansibleOutputList | jq -r "to_entries|map(\"\(.key)=\(.value)\")|.[]")
for key in "${!ANSIBLE_OUT[@]}"; do  curl -k -u $USER_USERNAME:$USER_PASSWORD $HOST/drip-api/user/v1.0/deployer/ansible/${ANSIBLE_OUT[$key]} 2>/dev/null | jq .result; done
```

## 7 Delete Resources 
```
curl -k -u $USER_USERNAME:$USER_PASSWORD -X DELETE $HOST/drip-api/user/v1.0/provisioner/$PROVISION_ID
```
### Documentation
* https://qcapi-drip.github.io/DRIP-integradation/resource_ProvisionController.html#resource_ProvisionController_delete_DELETE
***