## 1. Post top level plan:
```
curl https://raw.githubusercontent.com/QCAPI-DRIP/DRIP-integradation/master/plans/egi_2-level-0.yml -o egi_2-level-0.yml
PLAN_ID=`curl -k -u $USER_USERNAME:$USER_PASSWORD -X POST -H "Content-type: text/plain" --data-binary @egi_2-level-0.yml $HOST/drip-api/user/v1.0/planner/post/egi_2-level-0`
```
### Documentation
https://qcapi-drip.github.io/DRIP-integradation/resource_PlannerController.html#resource_PlannerController_postTop_POST

***
 

## 2. Post lower level plan:
```
curl https://raw.githubusercontent.com/QCAPI-DRIP/DRIP-integradation/master/plans/egi_2-level-1.yml -o egi_2-level-1.yml
curl -k -u $USER_USERNAME:$USER_PASSWORD -X POST -H "Content-type: text/plain" --data-binary @egi_2-level-1.yml $HOST/drip-api/user/v1.0/planner/post/1/egi_2-level-1/$PLAN_ID
```
### Documentation
https://qcapi-drip.github.io/DRIP-integradation/resource_PlannerController.html#resource_PlannerController_postLow_POST
***


## 3. Inspect uploaded plan:
```
curl -k -u $USER_USERNAME:$USER_PASSWORD -X GET $HOST/drip-api/user/v1.0/planner/$PLAN_ID/?format=yml
```
### Documentation
https://qcapi-drip.github.io/DRIP-integradation/resource_PlannerController.html#resource_PlannerController_get_GET

***
