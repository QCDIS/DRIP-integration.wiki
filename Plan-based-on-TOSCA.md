## Get plan
```
PLAN_ID=`curl -k -u $USER_USERNAME:$USER_PASSWORD $HOST/drip-api/user/v1.0/planner/plan/$TOSCA_ID`
```


You can set you preferred cloud provider and maximum number of VMs. Note this is a preference. DRIP may not use the provider specified
``` 
PLAN_ID=`curl -k -u $USER_USERNAME:$USER_PASSWORD $HOST/drip-api/user/v1.0/planner/plan/$TOSCA_ID/'?preferred_provider=ec2&max_vm=2'`
```

### Inspect plan: 
As YML
```
curl -k -u $USER_USERNAME:$USER_PASSWORD $HOST/drip-api/user/v1.0/planner/$PLAN_ID/?format=yml
```

As JSON
```
curl -k -u $USER_USERNAME:$USER_PASSWORD $HOST/drip-api/user/v1.0/planner/$PLAN_ID/?format=json
```
### Documentation
* https://qcapi-drip.github.io/DRIP-integration/resource_PlannerController.html#resource_PlannerController_plan_GET
* https://qcapi-drip.github.io/DRIP-integration/resource_PlannerController.html#resource_PlannerController_get_GET