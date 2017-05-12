## Post top level plan:
```
PLAN_ID=`curl -k -u $USER_USERNAME:$USER_PASSWORD -X POST -H "Content-type: text/plain" --data-binary @egi-level-0.yml $HOST/drip-api/user/v1.0/planner/post/egi-level-0`
```
### Documentation
https://qcapi-drip.github.io/DRIP-integradation/resource_PlannerController.html#resource_PlannerController_postTop_POST

***
 

Post lower level plan:
```
curl -k -u $USER_USERNAME:$USER_PASSWORD -X POST -H "Content-type: text/plain" --data-binary @egi-level-1.yml $HOST/drip-api/user/v1.0/planner/post/1/egi-level-1/$PLAN_ID
```
### Documentation
https://qcapi-drip.github.io/DRIP-integradation/resource_PlannerController.html#resource_PlannerController_postLow_POST

***


Inspect uploaded plan:
```
curl -k -u $USER_USERNAME:$USER_PASSWORD -X GET $HOST/drip-api/user/v1.0/planner/$PLAN_ID/?format=yml
```
### Documentation
https://qcapi-drip.github.io/DRIP-integradation/resource_PlannerController.html#resource_PlannerController_get_GET