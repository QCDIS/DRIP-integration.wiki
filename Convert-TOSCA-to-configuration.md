## Transform TOSCA description to docker-compose


```
CONFIGURATION_ID=`curl -k -u $USER_USERNAME:$USER_PASSWORD  $HOST/drip-api/user/v1.0/tosca/transform/$TOSCA_ID/?type=docker_compose`
```