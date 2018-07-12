# DRIP Hands on 
## Introduction 
The Dynamic Real-time infrastructure planner (DRIP) allows application developers to seamlessly customize virtual infrastructure, provisioning the virtual infrastructure deploy docker compose applications onto the virtual infrastructure, and scale both the docker services and the virtual infrastructure
In this tutorial will cover the following steps:
Provision VMs on the EGI FedCloud
Deploy a storm cluster implemented as docker compose application. On that storm cluster we will deploy a topology that contentiously processes in “nearly real-time" (NRT) values read from sensors to determine the quality of the measurements. The storm topology uses modified z score to detect outliers in the incoming values
Scale out the storm worker (called supervisor) and evaluate the effect on performance 

The figure shows the overall architecture. 


## Application Components and Concepts
Apache Storm: Is an open source distributed realtime computation system. It process streams of "real-time" data. It is basic components are Nimbus (a task coordinator) and Supervision ( a worker executing topologies). Topologies are pipelines where data streams are passed from one processing node to the next. A storm topology introduces latency in the data passing through it affecting how “recent” they are. 
RabbitMQ: RabbitMQ is an open source message broker.  Message brokers very simply put are queues that allow to publish and consume messages. They mediate communication among applications, minimizing the mutual awareness that applications should have of each other in order to be able to exchange messages, effectively implementing decoupling.
InfluxDB: Is an open-source time series database. Time series database are optimized for handling time series data, arrays of numbers indexed by time. They effectively store data in the form: <VALUE> <TIME> 
Grafana: Is a dashboard for displaying various metrics mainly from  time series databases through a web browser. 
Docker: It is a computer program that performs operating-system-level virtualization also known as containerization. In practice it may “contenalize” any application and can be used to deployed on any compatible VM or bare-metal machine. All containers use the same kernel and are therefore more lightweight than VMs. Containers are created from "images" which specify their precise contents. 
 
Figure 2 Shows the application and how each component is connected 

Figure 2. Application architecture 

## Requirements
All requests will be send to DRIP via postman so it is necessary to be installed 
Python 2.7 
Python pip (can be installed by typing on a terminal: python get-pip.py)
Pika python library (can be installed by typing:  pip install pika)



## Resources
The collection of requests to be imported in postman. These are all the requests to send to DRIP and can be downlaoded from here:  https://raw.githubuserconte`nt.com/QCAPI-DRIP/DRIP-integration/master/postman/collection/storm_usecase.postman_collection.json
The environment file. This file contains all the credentials and URL to send the requests to DRIP. This file will be provided to each student separately. The naming scheme is strotm_usecase_<USER_NAME>.postman_environment.json
The proxy certificate. This file allows us to create and delete VMs in the EGI FedCloud. This file will be provided to each student separately.
The docker-compose.yml file. This file descibes the application and how each container can conntact the other and can be downloaed here: https://raw.githubusercontent.com/skoulouzis/dockerfiles/master/storm/docker-compose.yml
The dashboard files. This files are used by grafana to pre-configure the dashboard. You can find the file here: https://raw.githubusercontent.com/skoulouzis/dockerfiles/master/storm/dashboards/storm-1530619599213.json and here https://raw.githubusercontent.com/botleg/swarm-monitoring/master/dashboard.json 
The python script generates random values to emulate and external sensor. The file can be found here: https://raw.githubusercontent.com/skoulouzis/lightning/demo/src/main/python/annotated_atomic_observation_rabbit_writer.py. To execute type python annotated_atomic_observation_rabbit_writer.py $MASTER_IP 10 . This will generate 10 random observations (messages) per second.  You can check if the message go to RabbitMQ by opening http://$MASTER_IP:15672/#/queues 
In case you can’t run the above script and use windows you can try this binary: https://github.com/skoulouzis/lightning/releases/download/v0.1-beta/random_value_generator.zip 

## Walkthrough 
-Start postman 


-Download the request collection file from: https://raw.githubusercontent.com/QCAPI-DRIP/DRIP-integration/master/postman/collection/storm_usecase.postman_collection.json

-Import the request collection file. This is a set of REST call that will be used to provision VMs, deploy the application etc. 


-Import the environment file (top right). This file contains all the credentials and URL to send the requests to DRIP. This file will be provided to each student separately. The naming scheme is strotm_usecase_<USER_NAME>.postman_environment.json


-First we need to provide to DRIP the EGI FedCloud proxy certificate. This file will be provided to each student separately. To so that select the first request from the top left



-On the middle panel select the “Body” of the request and press the button “Choose Files”  and upload the proxy certificate
 












-Press “Send” to upload to DRIP. The response will be a unique ID



-Select the next request from the top left panel called “Show plan” and press “Send” just like above. This will show a plan which is pre-loaded to DRIP. This plan will be used to provision two medium VMs from the EGI FedCloud.


-Next select the next rerequest called “Provision” and press “Send”. This request will provision the VMs. It usually takes several minutes to complete.  When the request is completed you will get back a unique ID that represents the provision details. 

-To see the provision details (IP address, OS and other information), select the request called “Get Provision Details”. If you scroll to the bottom you’ll see the IP addresses of the two VMs and their role in the swarm cluster. 

-Now we need to provide the application configuration  to DRIP. This is a docker-compose file that includes the storm cluster and other containers that will be used for monitoring. To do that select the next request called “Upload configuration”. 


-On the middle panel select the “Body” of the request and press the button “Choose Files”  and upload the docker-compose.yml file. Press “Send” to upload the file. The file is available here: https://raw.githubusercontent.com/skoulouzis/dockerfiles/master/storm/docker-compose.yml


- To inspect the file select the next request called “Show Configuration” and press “Send” 


-Select the next request called “Deploy” and press “Send”. This will deploy the application an the VMs we provisioned in the steps above. This request will take some time.


-Select the next request called “Get Deploy output” and press “Send”. This will show you all the containers running in the VMs.  It includes information like number of replicas, state, etc. 


-Now the application should be running on the provisioned VMs (it takes some time for the containers to boot). First we will check if RabbitMQ is up. To do that select the request called “Get Provision Details” and scroll to the bottom and copy the IP address of the VM with the role master











-Using a browser go to $MASTER_IP:15672. On the login page use guest/guest for username and password. If RabbitMQ is running you should see something like this: 



-Using a browser go to $MASTER_IP:3000. On the login page use admin/admin for username and password (you can skip the change username and password). If Grafana is running you should see something like this: 














-In Grafana select “Add data source” and fill in the following: 
Name: mydb
URL: http://influx:8086
Database: mydb
At the bottom of the page press “Save and Test”


-From the page above press “Back” and repeat the process with these details: 
Name: cadvisor
URL: http://influx:8086
Database: cadvisor
At the bottom of the page press “Save and Test”

- Next select “Dashboard” -> “Manage” to import a dashboard



- Select “Import” and upload the dashboard file. You can find the file here: https://raw.githubusercontent.com/skoulouzis/dockerfiles/master/storm/dashboards/storm-1530619599213.json. 



-Select the respective databases and press “Import”


-Do the same as above using this dashboard file: https://raw.githubusercontent.com/botleg/swarm-monitoring/master/dashboard.json. As a database select the cadisor database 


-Now we are ready to start sending observations to be analysed by storm. To do that execute the python script that will start generating random values. The file can be found here: https://raw.githubusercontent.com/skoulouzis/lightning/demo/src/main/python/annotated_atomic_observation_rabbit_writer.py. To execute type python annotated_atomic_observation_rabbit_writer.py $MASTER_IP 10 . This will generate 10 random observations (messages) per second.  You can check if the message go to RabbitMQ by opening http://$MASTER_IP:15672/#/queues 
If you can’t run the script from source and use winddows you may try this binary: https://github.com/skoulouzis/lightning/releases/download/v0.1-beta/random_value_generator.zip . Unzip the file open a terminal go to the unziped folder and type ‘annotated_atomic_observation_rabbit_writer.exe $MASTER_IP 10’ 






- If you switch to grafana at http://$MASTER_IP:3000/d/paq1Ybviz/new-dashboard-copy?refresh=30s&orgId=1 you’ll start to see the metrics. In this dashboard:
The top left panel measures storm's average latency.  That is the average time it takes a massage to “pass through “ storm. 
The top middle panel shows the rate at which messages are publish in RabbiMQ. The “measures” queue is where the observations are coming in storm while the “measures_quality_controlled” is queue where storm outputs the results 
The top left panel shows the VMs memory usage 
The bottom panel shows the observations. These  are values in celsius and are distinguished into two qualities: 0 for the accepted and 1 for the rejected 
 

-After some minutes of execution we’ll scale supervisor  (the storm worker) and evaluate the impact in performance. To do that switch to posman and select the “Scale out VM” and press “Send”. This will create one more VM

-After the new VM is created select the request called “Deploy” and press “Send”. This is necessary for the VM to join the cluster and allow storm to load balance the topology

-After the VM joined the cluster evaluate the performance metrics from grafana 

-At the end make sure you delete the VMs. To do that select the last request called “Delete Resources” 
