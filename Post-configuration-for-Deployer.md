## Playbook configurations:
### EuroArgo use case:
```
curl https://raw.githubusercontent.com/QCAPI-DRIP/DRIP-integration/master/playbooks/euroArgo_conf_playbook.yml -o euroArgo_conf_playbook.yml

CONFIGURATION_ID=`curl -k -u $USER_USERNAME:$USER_PASSWORD -X POST -H "Content-type: text/plain" --data-binary @euroArgo_conf_playbook.yml $HOST/drip-api/user/v1.0/deployer/configuration/post`
```
### Configure influxDB for monitoring:
```
curl https://raw.githubusercontent.com/QCAPI-DRIP/DRIP-integration/master/playbooks/InfluxDB.yml -o InfluxDB.yml

CONFIGURATION_ID=`curl -k -u $USER_USERNAME:$USER_PASSWORD -X POST -H "Content-type: text/plain" --data-binary @InfluxDB.yml $HOST/drip-api/user/v1.0/deployer/configuration/post`
```

### MOG to run via compose:

```
curl https://raw.githubusercontent.com/QCAPI-DRIP/DRIP-integration/master/playbooks/install_docker-compose.yml -o install_docker-compose.yml

CONFIGURATION_ID=`curl -k -u $USER_USERNAME:$USER_PASSWORD -X POST -H "Content-type: text/plain" --data-binary @install_docker-compose.yml $HOST/drip-api/user/v1.0/deployer/configuration/post`
```

## Docker  composer configuration
### Spark Cluster
```
curl https://raw.githubusercontent.com/QCAPI-DRIP/DRIP-integration/master/docker-composer/spark_cluster/docker-compose.yml -o docker-compose.yml

CONFIGURATION_ID=`curl -k -u $USER_USERNAME:$USER_PASSWORD -X POST -H "Content-type: text/plain" --data-binary @docker-compose.yml $HOST/drip-api/user/v1.0/deployer/configuration/post`
```
### Switch Monitoring
```
curl https://raw.githubusercontent.com/QCAPI-DRIP/DRIP-integration/master/docker-composer/monitoring_experiment/docker-compose.yml -o docker-compose.yml

CONFIGURATION_ID=`curl -k -u $USER_USERNAME:$USER_PASSWORD -X POST -H "Content-type: text/plain" --data-binary @docker-compose.yml $HOST/drip-api/user/v1.0/deployer/configuration/post`
```

### BEIA with Switch Monitoring
```
curl https://raw.githubusercontent.com/QCAPI-DRIP/DRIP-integration/master/docker-composer/beia/docker-compose.yml -o docker-compose.yml

CONFIGURATION_ID=`curl -k -u $USER_USERNAME:$USER_PASSWORD -X POST -H "Content-type: text/plain" --data-binary @docker-compose.yml $HOST/drip-api/user/v1.0/deployer/configuration/post`
```

### BEIA
```
curl https://gist.githubusercontent.com/vladwing/eb1df0f52d2d58a761486685de6b001b/raw/bbebab356fff99408137bea70795770cba46390e/docker-compose.yml -o docker-compose.yml

CONFIGURATION_ID=`curl -k -u $USER_USERNAME:$USER_PASSWORD -X POST -H "Content-type: text/plain" --data-binary @docker-compose.yml $HOST/drip-api/user/v1.0/deployer/configuration/post`
```


### Application Logging
```
curl https://raw.githubusercontent.com/QCAPI-DRIP/DRIP-integration/master/docker-composer/logging/docker-compose.yml -o docker-compose.yml

CONFIGURATION_ID=`curl -k -u $USER_USERNAME:$USER_PASSWORD -X POST -H "Content-type: text/plain" --data-binary @docker-compose.yml $HOST/drip-api/user/v1.0/deployer/configuration/post`
```

### Resource Monitoring
```
curl https://raw.githubusercontent.com/QCAPI-DRIP/DRIP-integration/master/docker-composer/monitoring_cAdvisor/docker-compose.yml -o docker-compose.yml

CONFIGURATION_ID=`curl -k -u $USER_USERNAME:$USER_PASSWORD -X POST -H "Content-type: text/plain" --data-binary @docker-compose.yml $HOST/drip-api/user/v1.0/deployer/configuration/post`
```

***
## Documentation
* https://qcapi-drip.github.io/DRIP-integration/resource_ConfigurationController.html#resource_ConfigurationController_post_POST
***