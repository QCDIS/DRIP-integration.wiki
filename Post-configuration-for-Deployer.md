## For playbook configurations: 
```
curl https://raw.githubusercontent.com/QCAPI-DRIP/DRIP-integradation/master/playbooks/euroArgo_conf_playbook.yml -o euroArgo_conf_playbook.yml

CONFIGURATION_ID=`curl -k -u $USER_USERNAME:$USER_PASSWORD -X POST -H "Content-type: text/plain" --data-binary @euroArgo_conf_playbook.yml $HOST/drip-api/user/v1.0/deployer/configuration/post`
```

***

## For docker  composer configurations: 
```
curl https://raw.githubusercontent.com/QCAPI-DRIP/DRIP-integradation/master/docker-composer/spark_cluster/docker-compose.yml -o docker-compose.yml

CONFIGURATION_ID=`curl -k -u $USER_USERNAME:$USER_PASSWORD -X POST -H "Content-type: text/plain" --data-binary @docker-compose.yml $HOST/drip-api/user/v1.0/deployer/configuration/post`
```

#### Documentation
* https://qcapi-drip.github.io/DRIP-integradation/resource_ConfigurationController.html#resource_ConfigurationController_post_POST
* https://qcapi-drip.github.io/DRIP-integradation/resource_DeployController.html#resource_DeployController_deploy_POST
* https://qcapi-drip.github.io/DRIP-integradation/json_DeployRequest.html
***