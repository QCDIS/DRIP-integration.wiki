## Get plan
```
PLAN_ID=`curl -k -u $USER_USERNAME:$USER_PASSWORD $HOST/drip-api/user/v1.0/planner/plan/$TOSCA_ID`
```
### Documentation
https://qcapi-drip.github.io/DRIP-integration/resource_PlannerController.html#resource_PlannerController_plan_GET