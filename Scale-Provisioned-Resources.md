## 1. Choose the scaling part of the provision

```
curl -k -u $USER_USERNAME:$USER_PASSWORD -X GET $HOST/drip-api/user/v1.0/provisioner/$PROVISION_ID | jq .keyValue.topology_main.topologies
```

The output will look like this:
```JSON
[
  {
    "topology": "egi_3A-level-1",
    "cloudProvider": "EGI",
    "domain": "CESNET",
    "status": "running",
    "tag": "fixed",
    "statusInfo": "provisioning overhead: 35988; configuration overhead: 11963",
    "copyOf": null,
    "sshKeyPairId": "816a76d2-af0f-4267-82ec-1c9ba4765021"
  },
  {
    "topology": "egi_3B-level-1",
    "cloudProvider": "EGI",
    "domain": "CESNET",
    "status": "running",
    "tag": "scaling",
    "statusInfo": "provisioning overhead: 35609; configuration overhead: 7389",
    "copyOf": null,
    "sshKeyPairId": "9a8d25cb-3faf-4ba3-bfca-8b71de9748e1"
  }
]
```
Look the topologies with the ```"tag": "scaling"```
In this case we set:
```
TOPOLOGY_NAME=egi_3B-level-1
NUM_OF_INSTANCES=3
```
This means that the topology ``egi_3B-level-1`` will have two extra VMs. 

## 2. Request the scale 
```
curl -k -u $USER_USERNAME:$USER_PASSWORD -H "Content-type: application/json" -X POST -d "{\"scaleTargetID\": \"$PROVISION_ID\",\"scaleTargetName\": \"$TOPOLOGY_NAME\",\"numOfInstances\":\"$NUM_OF_INSTANCES\"}" $HOST/drip-api/user/v1.0/provisioner/scale
```

### 3. Look for the additional VMs
```
curl -k -u $USER_USERNAME:$USER_PASSWORD -X GET $HOST/drip-api/user/v1.0/provisioner/$PROVISION_ID | jq .deployParameters
```
