## Post a TOSCA description

### MOG use case 
```
curl https://raw.githubusercontent.com/QCAPI-DRIP/DRIP-integration/master/tosca/mog.yml -o tosca.yml
TOSCA_ID=`curl -k -u $USER_USERNAME:$USER_PASSWORD -X POST -H "Content-type: text/plain" --data-binary @tosca.yml  $HOST/drip-api/user/v1.0/tosca/post`
```


### BEIA use case 
```
curl https://raw.githubusercontent.com/QCAPI-DRIP/DRIP-integration/master/tosca/beia.yml -o tosca.yml
TOSCA_ID=`curl -k -u $USER_USERNAME:$USER_PASSWORD -X POST -H "Content-type: text/plain" --data-binary @tosca.yml  $HOST/drip-api/user/v1.0/tosca/post`
```
## Get the TOSCA description
As YML
```
curl -k -u $USER_USERNAME:$USER_PASSWORD $HOST/drip-api/user/v1.0/tosca/$TOSCA_ID/?format=yml
```
As JSON
```
curl -k -u $USER_USERNAME:$USER_PASSWORD $HOST/drip-api/user/v1.0/tosca/$TOSCA_ID/?format=json
```
### Documentation: 
* https://qcapi-drip.github.io/DRIP-integration/resource_ToscaController.html#resource_ToscaController_post_POST
* https://qcapi-drip.github.io/DRIP-integration/resource_ToscaController.html#resource_ToscaController_get_GET