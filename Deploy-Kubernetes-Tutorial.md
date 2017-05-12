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
### Documentation: 
* https://qcapi-drip.github.io/DRIP-integradation/resource_CloudCredentialsController.html#resource_CloudCredentialsController_postCredentials_POST
* https://qcapi-drip.github.io/DRIP-integradation/json_CloudCredentials.html


## 3. Post a TOSCA description:
```
curl -k -u $USER_USERNAME:$USER_PASSWORD -H "Content-type: text/plain" -X POST --data-binary '
tosca_definitions_version: tosca_simple_yaml_1_0
description: example file for infrastructure planner
repositories:
    MOG_docker_hub: 
      description: MOG project’s code repository in GitHub
      url: https://github.com/switch-project/mog
      credential:
        protocol: xauth
        token_type: X-Auth-Token
        # token encoded in Base64
        token: 604bbe45ac7143a79e14f3158df67091
artifact_types:
  tosca.artifacts.Deployment.Image.Container.Docker:
    derived_from: tosca.artifacts.Deployment.Image
data_types:
  Switch.datatypes.QoS.AppComponent:
    derived_from: tosca.datatypes.Root
    properties:
      response_time:
        type: string
  Switch.datatypes.Application.Connection.EndPoint:
    derived_from: tosca.datatypes.Root
    properties:
      address:
        type: string
      component_name:
        type: string
      netmask:
        type: string
      port_name:
        type: string
  Switch.datatypes.Application.Connection.Multicast:
    derived_from: tosca.datatypes.Root
    properties:
      multicastAddrIP:
        type: string
      multicastAddrPort:
        type: integer
  Switch.datatypes.Network.EndPoint:
    derived_from: tosca.datatypes.Root
    properties:
      address:
        type: string
      host_name:
        type: string
      netmask:
        type: string
      port_name:
        type: string
  Switch.datatypes.Network.Multicast:
    derived_from: tosca.datatypes.Root
    properties:
      multicastAddrIP:
        type: string
      multicastAddrPort:
        type: integer
node_types:
  Switch.nodes.Application.Container.Docker:
    derived_from: tosca.nodes.Container.Application
    properties:
      QoS:
        type: Switch.datatypes.QoS.AppComponent
    artifacts:
      docker_image:
        type: tosca.artifacts.Deployment.Image.Container.Docker
    interfaces:
      Standard:
        create:
          inputs:
            command:
              type: string
            exported_ports:
              type: list
              entry_schema:
                type: string
            port_bindings:
              type: list
              entry_schema:
                type: string
  Switch.nodes.Application.Container.Docker.MOG.InputDistributor:
    derived_from: Switch.nodes.Application.Container.Docker
    artifacts:
      docker_image:
        type: tosca.artifacts.Deployment.Image.Container.Docker
        file: "mogswitch/InputDistributor:1.0"
        repository: MOG_docker_hub
    properties:
      inPort: 
        type: integer
      waitingTime:
        type: integer
      multicastAddrIP:
        type: string
      multicastAddrPort:
        type: integer
      videoWidth:
        type: integer
      videoHeight:
        type: integer
  Switch.nodes.Application.Container.Docker.MOG.ProxyTranscoder:
    derived_from: Switch.nodes.Application.Container.Docker 
    artifacts:
      docker_image:
        type: tosca.artifacts.Deployment.Image.Container.Docker
        file: "mogswitch/ProxyTranscoder:1.0"
        repository: MOG_docker_hub
    properties:
      multicastAddrIP: 
        type: string
      multicastAddrPort:
        type: integer
      videoWidth:
        type: integer
      videoHeight:
        type: integer
  Switch.nodes.Application.Connection:
    derived_from: tosca.nodes.Root 
    properties:
      source:
        type: Switch.datatypes.Application.Connection.EndPoint
      target:
        type: Switch.datatypes.Application.Connection.EndPoint
      bandwidth:
        type: string
      latency: 
        type: string
      jitter:  
        type: string
      multicast:
        type: Switch.datatypes.Application.Connection.Multicast
  Switch.nodes.Compute:
    derived_from: tosca.nodes.Compute
    properties:
      OStype:
        type: string
      nodetype:
        type: string
      domain:
        type: string
      public_address:
        type: string
      ethernet_port:
        type: list
        entry_schema:
          type: tosca.datatypes.network.NetworkInfo
      script:
        type: string
      installation:
        type: string
      ssh_credential:
        type: tosca.datatypes.Credential
  Switch.nodes.Network:
    derived_from: tosca.nodes.network.Network
    properties:
      bandwidth:
        type: string
      latency:
        type: string
      jitter:
        type: string
      source:
        type: Switch.datatypes.Network.EndPoint
      target:
        type: Switch.datatypes.Network.EndPoint
      multicast:
        type: Switch.datatypes.Network.Multicast
topology_template
  node_templates:
    2d13d708e3a9441ab8336ce874e08dd1:
      type: Switch.nodes.Application.Container.Docker.MOG.InputDistributor
      artifacts:
        docker_image:
          file: "mogswitch/InputDistributor:1.0"
          type: tosca.artifacts.Deployment.Image.Container.Docker
          repository: MOG_docker_hub
      properties:
        QoS:
          response_time: 30ms
        inPort: 2000
        waitingTime: 5
        multicastAddrIP: 255.2.2.0
        multicastAddrPort: 3000
        videoWidth: 176
        videoHeight: 100
      interfaces:
        Standard:
          create:
            implementation: docker_image
            inputs:
              command: InputDistributor
              exported_ports:
                - 2000
              port_bindings:
                - "2000:2000"
                - "3000:3000"

    8fcc1788d9ee462c826572c79fdb2a6a:
      type: Switch.nodes.Application.Container.Docker.MOG.ProxyTranscoder
      artifacts:
        docker_image:
          file: "mogswitch/ProxyTranscoder:1.0"
          type: tosca.artifacts.Deployment.Image.Container.Docker
          repository: MOG_docker_hub
      properties:
        QoS:
          response_time: 30ms
        multicastAddrIP: 255.2.2.0
        multicastAddrPort: 3000
        videoWidth: 176
        videoHeight: 100
      interfaces:
        Standard:
          create:
            implementation: docker_image
            inputs:
              command: ProxyTranscoder
              exported_ports:
                - 80
              port_bindings:
                - "8080:80"

    5e0add703c8a43938a39301f572e46c0:
      type: Switch.nodes.Application.Connection
      properties:
        source:
          address: 192.168.21.11
          component_name: 2d13d708e3a9441ab8336ce874e08dd1
          netmask: 255.255.255.0
          port_name: "inputDistributor_out"
        target:
          address: 192.168.21.12
          component_name: 8fcc1788d9ee462c826572c79fdb2a6a
          netmask: 255.255.255.0
          port_name: "proxyTranscoder_in"
        latency: 30ms
        bandwidth: 130MB/s
        jitter: 500ms
        multicast:
          multicastAddrIP: 255.2.2.0
          multicastAddrPort: 3000' $HOST/drip-api/user/v1.0/tosca/post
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
curl -k -u $USER_USERNAME:$USER_PASSWORD $HOST/drip-api/user/v1.0/planner/plan/$TOSCA_ID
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
curl -k -u $USER_USERNAME:$USER_PASSWORD -H "Content-type: application/json" -X POST -d "{\"cloudCredentialsIDs\":[\"$CLOUD_CREDENTIAL_ID\"],\"planID\": \"$PLAN_ID\"}" $HOST/drip-api/user/v1.0/provisioner/provision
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
***
### 6.5 Deploy ansible (it may take some time):
#### 6.5.1 Post playbook:
```
curl -o sysbench_playbook.yml https://raw.githubusercontent.com/QCAPI-DRIP/DRIP-integradation/master/playbooks/sysbench_playbook.yml 

curl -k -u $USER_USERNAME:$USER_PASSWORD -X POST -H "Content-type: text/plain" --data-binary @sysbench_playbook.yml $HOST/drip-api/user/v1.0/deployer/configuration/post
```
***
#### 6.5.2 Run playbook:
```
curl -k -u $USER_USERNAME:$USER_PASSWORD -H "Content-type: application/json" -X POST -d "{\"provisionID\":\"$PROVISION_ID\",\"managerType\":\"ansible\",\"configurationID\":\"$CONFIGURATION_ID\"}" $HOST/drip-api/user/v1.0/deployer/deploy
```
#### Documentation
* https://qcapi-drip.github.io/DRIP-integradation/resource_ConfigurationController.html#resource_ConfigurationController_post_POST
* https://qcapi-drip.github.io/DRIP-integradation/resource_DeployController.html#resource_DeployController_deploy_POST
* https://qcapi-drip.github.io/DRIP-integradation/json_DeployRequest.html
***
### 6.4 Get deployment response:
```
curl -k -u $USER_USERNAME:$USER_PASSWORD $HOST/drip-api/user/v1.0/deployer/$DEPLOY_ID
```
#### Documentation
* https://qcapi-drip.github.io/DRIP-integradation/resource_DeployController.html#resource_DeployController_get_GET
* https://qcapi-drip.github.io/DRIP-integradation/json_DeployResponse.html
***
### 6.4 Get ansible output:
```
curl -k -u $USER_USERNAME:$USER_PASSWORD $HOST/drip-api/user/v1.0/deployer/ansible/$ANSIBLE_ID
```
#### Documentation
https://qcapi-drip.github.io/DRIP-integradation/resource_AnsibleOutputController.html#resource_AnsibleOutputController_getIds_GET

