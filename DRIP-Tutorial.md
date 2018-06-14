# Introduction

The Dynamic Real-time infrastructure planner (DRIP) allows application developers to seamlessly customize virtual infrastructure, provisioning the virtual infrastructure deploy docker compose applications onto the virtual infrastructure, and scale both the docker services and the virtual infrastructure

In this tutorial will cover the following steps:
1. Provisos VMs on the EGI FedCloud 
2. Deploy a [storm](https://storm.apache.org/) cluster implemented as docker compose application. On that storm cluster we will deploy a topology that contentiously processes in nearly ["real-time" (NRT)](https://en.wikipedia.org/wiki/Real-time_computing) values read from sensors to determine the quality of the measurements. The storm topology uses [modified z score](https://www.ibm.com/support/knowledgecenter/SSWLVY_1.0.0/com.ibm.spss.analyticcatalyst.help/analytic_catalyst/modified_z.html) to detect outliers in the incoming values
3. Deploy a monitoring container to collect performance metrics (CPU, memory usage etc.) from the docker containers running on the VMs 
4. Scale out the storm worker (called supervisor) to improve performance 

<img src="https://raw.githubusercontent.com/QCAPI-DRIP/DRIP-integration/master/images/tutorial_arch.png" width="100">

![Architecture|small](https://raw.githubusercontent.com/QCAPI-DRIP/DRIP-integration/master/images/tutorial_arch.png).



