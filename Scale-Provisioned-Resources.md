## 1. Choose the scaling part of the provision

```
curl -k -u $USER_USERNAME:$USER_PASSWORD -X GET $HOST/drip-api/user/v1.0/provisioner/$PROVISION_ID | jq .keyValue.
```

The output will look like this:
```JSON
{
  "egi_3A-level-1": {
    "subnets": null,
    "connections": [
      {
        "name": "c1",
        "source": {
          "componentName": "nodeA",
          "portName": "p1",
          "netmask": "24",
          "address": "192.168.3.11"
        },
        "target": {
          "componentName": "nodeB",
          "portName": "p1",
          "netmask": "24",
          "address": "192.168.3.10"
        },
        "bandwidth": "10000000",
        "latency": "200"
      }
    ],
    "components": [
      {
        "name": "nodeA",
        "type": "switch/compute",
        "nodeType": "medium",
        "OStype": "Ubuntu 14.04",
        "defaultSSHAccount": "ubuntu",
        "script": null,
        "role": "master",
        "dockers": null,
        "clusterType": null,
        "publicAddress": "xxx.xxx.xxx.xxx",
        "ethernetPort": [
          {
            "name": "p1",
            "connectionName": "c1.source"
          }
        ],
        "VMResourceID": "https://carach5.ics.muni.cz:11443/compute/98985"
      },
      {
        "name": "nodeB",
        "type": "switch/compute",
        "nodeType": "medium",
        "OStype": "Ubuntu 14.04",
        "defaultSSHAccount": "ubuntu",
        "script": null,
        "role": "slave",
        "dockers": null,
        "clusterType": null,
        "publicAddress": "xxx.xxx.xxx.xxx",
        "ethernetPort": [
          {
            "name": "p1",
            "connectionName": "c1.target"
          }
        ],
        "VMResourceID": "https://carach5.ics.muni.cz:11443/compute/98984"
      }
    ]
  },
  "egi_3B-level-1": {
    "subnets": null,
    "connections": null,
    "components": [
      {
        "name": "nodeB",
        "type": "switch/compute",
        "nodeType": "medium",
        "OStype": "Ubuntu 14.04",
        "defaultSSHAccount": "ubuntu",
        "script": null,
        "role": "slave",
        "dockers": null,
        "clusterType": null,
        "publicAddress": "xxx.xxx.xxx.xxx",
        "ethernetPort": null,
        "VMResourceID": "https://carach5.ics.muni.cz:11443/compute/98983"
      }
    ]
  },
  "topology_main": {
    "publicKeyPath": "name@id_rsa.pub",
    "userName": "vm_user",
    "topologies": [
      {
        "topology": "egi_3A-level-1",
        "cloudProvider": "EGI",
        "domain": "CESNET",
        "status": "running",
        "tag": "fixed",
        "statusInfo": "provisioning overhead: 37550; configuration overhead: 11776",
        "copyOf": null,
        "sshKeyPairId": "e7ab11dc-3dfa-4481-bd1f-adc1b46f6237"
      },
      {
        "topology": "egi_3B-level-1",
        "cloudProvider": "EGI",
        "domain": "CESNET",
        "status": "running",
        "tag": "scaling",
        "statusInfo": "provisioning overhead: 35545; configuration overhead: 7213",
        "copyOf": null,
        "sshKeyPairId": "9427ad6f-0bfc-4baf-8486-b839749a84ee"
      }
    ],
    "connections": [
      {
        "name": "linkX",
        "source": {
          "componentName": "egi_3A-level-1.nodeA",
          "portName": "p1",
          "netmask": "24",
          "address": "192.168.3.11",
          "ethName": "top_0",
          "scalingPool": null
        },
        "target": {
          "componentName": "egi_3B-level-1.nodeB",
          "portName": "p2",
          "netmask": "24",
          "address": "192.168.3.12",
          "ethName": "top_0",
          "scalingPool": "192.168.3.12-192.168.3.20"
        },
        "bandwidth": "10000000",
        "latency": "200"
      }
    ]
  }
}
```
Look in ``topologies`` the topologies with the ```"tag": "scaling"```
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
