Welcome to the DRIP-integradation wiki!

# About DRIP 
Dynamic Real-time infrastructure planner (DRIP) is a collection of modular components that allows application developers to seamlessly plan a customized virtual infrastructure based on application level constraints of QoS and resource budgets, provisioning the virtual infrastructure using standardized interface (e.g., TOSCA and OCCI), deploy application components onto the virtual infrastructure, and start the execution.


The DRIP is developed by the research team of Quality Critical Applications on Programmable Infrastructure (QCAPI) in the [System and Network Engineering Research Group (SNE)](https://ivi.fnwi.uva.nl/sne/) at University of Amsterdam. The development of DRIP is coordinated by Zhiming Zhao. Core developers include Junchao Wang, Huan Zhou, Yang Hu, Paul Martin, Arie Taal and Spiros Koulouzis. 

The DRIP components are developed in open source under the Apache license; the software has been containerized and can be provisioned and deployed on federated virtual infrastructures. The development of DRIP is supported by the European Union Horizon 2020 research and innovation program under grant agreements No. 643963 (SWITCH), No. 654182 (ENVRIPLUS) and No. 676247 (VRE4EIC).

# Key components
The DRIP system contains a number of micro services (agents):

![](https://staff.fnwi.uva.nl/z.zhao/software/drip/index_files/image002.png)

Key components:

1. The DRIP manager will be implemented as a Web service in close communication with the SIDE backend, splitting the SIDE-specific application specification functionality from the DRIP-specific infrastructure management functionality (and allowing DRIP functions to be potentially invoked by clients other than SIDE). The DRIP manager will provide a RESTful interface via which individual components can be invoked independently or in tandem.
2. The infrastructure planner (planning agent) will use the adapted partial critical path algorithm to produce infrastructure topologies based on application workflows specified in YAML in compliance with the TOSCA specification.
3.The infrastructure provisioner (provisioning agent) takes the infrastructure plans produced by the planner using TOSCA as input, and directs the provisioning of virtual infrastructure onto underlying infrastructure services. It uses OCCI as default provisioning interface, and currently has been tested on ExoGENI, EC2 and EGI fed cloud.
4.The deployment agent installs application components onto provisioned infrastructure.
5.A cloud broker (discovery agent) periodically updates the provider information, resource types, and the performance information of the application components on specific resource types in the knowledge base.
6.A knowledge base uses the semantic models developed in the SWITCH and ENVRIPLUS projects, and maintains the descriptions of the cloud providers, resource types, performance characteristics, and other relevant information. The knowledge base also provide interface for these agents to look up provider, resources and the runtime status during the execution.
7.A number of control agents wrap the programmability provided by the virtual infrastructures, e.g., horizontal and vertical scaling of virtual machines, and provide interface for application to dynamically manipulate the infrastructure at runtime.

![](https://raw.githubusercontent.com/QCAPI-DRIP/DRIP-integradation/master/images/logo-sne-big-flat_100x75.png)
![](https://github.com/QCAPI-DRIP/DRIP-integradation/blob/master/images/switch_100x100.png)
![](https://raw.githubusercontent.com/QCAPI-DRIP/DRIP-integradation/master/images/envri_200x150.png)

