## 1. Post top level plan:
```
curl https://raw.githubusercontent.com/QCAPI-DRIP/DRIP-integradation/master/plans/plan.yml -o plan.yml
curl -k -u $USER_USERNAME:$USER_PASSWORD -X POST -H "Content-type: text/plain" --data-binary @plan.yml $HOST/drip-api/user/v1.0/planner/vereify_plan/
```
### Documentation

https://qcapi-drip.github.io/DRIP-integradation/resource_PlannerController.html#resource_PlannerController_verifyPlan_POST

***