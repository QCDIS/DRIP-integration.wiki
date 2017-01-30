# Deploy

1. Get the Docker file from [here](https://raw.githubusercontent.com/QCAPI-DRIP/DRIP-integradation/master/Dockerfiles/SimplePlanner%2BProvisioner%2BDeployer/Dockerfile)  
2. Build and runt the container (instructions on how to build and run can be found [here](https://docs.docker.com/engine/reference/builder/) and [here](https://docs.docker.com/engine/reference/run/) ) 
3. Assuming that the docker container was assigned the IP 172.17.0.2, you can check that the tomcat server is up by pointing your browser to http://172.17.0.2:8080/

#Usage Example 

Get the drip client from [here](https://raw.githubusercontent.com/QCAPI-DRIP/DRIP-integradation/master/scripts/drip_client.sh) 

***

Register a new account:
```
./drip_client.sh -l 172.17.0.2 -o register -u test -p 123
```
The output should be something like: 
```
Success: User test is registered!MT
```
***

Get a sample components description file from [here](https://raw.githubusercontent.com/QCAPI-DRIP/DRIP-integradation/master/etc/input.yaml) and submit it to for planning: 
```
./drip_client.sh -l 172.17.0.2 -o plan -u test -p 123 -c input.yaml
```
The output should be something like: 
```XML
<?xml version="1.0" encoding="UTF-8"?>
<result><status/><info/><file name="planner_output_all.yml" level="0">topologies:\n  - topology: 4d1eb4f6-fb17-48e8-8670-a753f0ffd8fd\n    cloudProvider: EC2\n</file><file name="4d1eb4f6-fb17-48e8-8670-a753f0ffd8fd.yml" level="1">publicKeyPath: /Users/zh9314/SWITCH/users/zh9314/files/1479928399024/id_dsa.pub\nuserName: zh9314\nsubnets:\n  - name: s1\n    subnet: 192.168.10.0\n    netmask: 255.255.255.0\ncomponents:\n  - name: 23852656-a19e-4e73-9a27-3a5f512a9242\n    type: Switch.nodes.Compute\n    nodetype: t2.medium\n    OStype: "Ubuntu 16.04"\n    domain: "ec2.us-east-1.amazonaws.com"\n    script: null\n    installation: null\n    role: master\n    dockers: "mogswitch/InputDistributor"\n    public_address: 23852656-a19e-4e73-9a27-3a5f512a9242\n    ethernet_port: \n      - name: p1\n        subnet_name: s1\n        address: 192.168.10.10 \n  - name: 4e64d56c-1d83-4c57-9471-e81b03fd5317\n    type: Switch.nodes.Compute\n    nodetype: t2.medium\n    OStype: "Ubuntu 16.04"\n    domain: "ec2.us-east-1.amazonaws.com"\n    script: null\n    installation: null\n    role: slave\n    dockers: "mogswitch/ProxyTranscoder"\n    public_address: 4e64d56c-1d83-4c57-9471-e81b03fd5317\n    ethernet_port: \n      - name: p1\n        subnet_name: s1\n        address: 192.168.10.11 \n</file></result>
```
At the same time files `plan.xml` and `planning_result.xml` should be generated
***

Upload the plan: 
```
./drip_client.sh -l 172.17.0.2 -o upload -u test -p 123
```
This should generate files `upload.xml` and `actionNumber`

***
Assuming you have an Amazon Cloud account and the corresponding key, key id and certificates set the configuration: 
```
./drip_client.sh -l 172.17.0.2 -o configureEC2 -u test -p 123 -i AKAKAKAKAKAKAK -k o99ifo99ifo99ifo99ifo99ifo99if -d Virginia.pem,California.pem
```
Note: The certificates Virginia.pem and California.pem must be separated by commas without spaces
***

Optional. If you wish to log in to the VMs generated you need to upload your public key (preferably rsa). Instructions on how to generate these keys can be found [here](https://help.ubuntu.com/community/SSH/OpenSSH/Keys)
```
./drip_client.sh -l 172.17.0.2 -o confUserKey -u test -p 123 -s ~/.ssh/id_rsa.pub 
```
***

Optional. If you wish to run a predefined script on the VMs, you should upload it by using: 
```
./drip_client.sh -l 172.17.0.2 -o confscript -u test -p 123 -r sample.sh 
```
***
Execute provisioning: 
```
./drip_client.sh -l 172.17.0.2 -o execute -u test -p 123 
```

***
Finally deploy a kubernetes cluster: 
```
./drip_client.sh -l 172.17.0.2 -o deploy -u test -p 123 
```