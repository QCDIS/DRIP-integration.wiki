## Logs from DRIP

Calls to DRIP are blocking. Some of these calls may take a long time to complete therefore it is useful to have some feedback on the progress of the call. 
This endpoint acts as a LIFO queue. Log events are send from the DRIP components and each time a user makes a call she receives one log event at the time. If no event is on the queue there is no response. 
To get a log event:

```
while true; do curl -s -m 3 -k -u $USER_USERNAME:$USER_PASSWORD $HOST/drip-api/user/v1.0/logs | jq .; sleep 0.1; done;
```

## Logs from Applications
To get the log events for deployed applications (dockers) you first need to deploy logspout on the swarm cluster and then the target application. 

See [here](https://github.com/QCAPI-DRIP/DRIP-integration/wiki/Post-configuration-for-Deployer#application-logging) and [here](https://github.com/QCAPI-DRIP/DRIP-integration/wiki/Deploy-docker-composer-configuration#1-deploy-swarm-cluster-with-docker-composer-configuration) for deploying the [logspout](https://github.com/gliderlabs/logspout) to the provisioned infrastructure. 

Get log router IP:
```
LOG_ROUTER_IP=`curl -k -u $USER_USERNAME:$USER_PASSWORD $HOST/drip-api/user/v1.0/provisioner/$PROVISION_ID | jq -r .deployParameters[0].ip`
```

Start getting the logs of any application (docker) deployed on the provisioned resources:
```
curl -H "Content-type: application/json"  http://$LOG_ROUTER_IP:8000/logs

``` 
  