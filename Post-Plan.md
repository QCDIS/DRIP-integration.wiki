# Post Plan for FedCloud (one VM)

## 1. Post top level plan:
```
curl https://raw.githubusercontent.com/QCAPI-DRIP/DRIP-integration/master/plans/egi-level-0.yml -o egi-level-0.yml
PLAN_ID=`curl -k -u $USER_USERNAME:$USER_PASSWORD -X POST -H "Content-type: text/plain" --data-binary @egi-level-0.yml $HOST/drip-api/user/v1.0/planner/post/egi-level-0`
```

***

## 2. Post lower level plan:
```
curl https://raw.githubusercontent.com/QCAPI-DRIP/DRIP-integration/master/plans/egi-level-1.yml -o egi-level-1.yml
curl -k -u $USER_USERNAME:$USER_PASSWORD -X POST -H "Content-type: text/plain" --data-binary @egi-level-1.yml $HOST/drip-api/user/v1.0/planner/post/1/egi-level-1/$PLAN_ID
```


## 3. Inspect uploaded plan:
```
curl -k -u $USER_USERNAME:$USER_PASSWORD -X GET $HOST/drip-api/user/v1.0/planner/$PLAN_ID/?format=yml
```
***

# Post Plan for FedCloud (two VMs)
## 1. Post top level plan:
```
curl https://raw.githubusercontent.com/QCAPI-DRIP/DRIP-integration/master/plans/egi_2-level-0.yml -o egi_2-level-0.yml
PLAN_ID=`curl -k -u $USER_USERNAME:$USER_PASSWORD -X POST -H "Content-type: text/plain" --data-binary @egi_2-level-0.yml $HOST/drip-api/user/v1.0/planner/post/egi_2-level-0`
```
 

## 2. Post lower level plan:
```
curl https://raw.githubusercontent.com/QCAPI-DRIP/DRIP-integration/master/plans/egi_2-level-1.yml -o egi_2-level-1.yml
curl -k -u $USER_USERNAME:$USER_PASSWORD -X POST -H "Content-type: text/plain" --data-binary @egi_2-level-1.yml $HOST/drip-api/user/v1.0/planner/post/1/egi_2-level-1/$PLAN_ID
```


## 3. Inspect uploaded plan:
```
curl -k -u $USER_USERNAME:$USER_PASSWORD -X GET $HOST/drip-api/user/v1.0/planner/$PLAN_ID/?format=yml
```
***

# Post Scaling Plan for FedCloud

## 1. Post top level plan:
```
curl https://raw.githubusercontent.com/QCAPI-DRIP/DRIP-integration/master/plans/egi_scaling-level-0.yml -o egi_scaling-level-0.yml
PLAN_ID=`curl -k -u $USER_USERNAME:$USER_PASSWORD -X POST -H "Content-type: text/plain" --data-binary @egi_scaling-level-0.yml $HOST/drip-api/user/v1.0/planner/post/egi_scaling-level-0`
```

***
 

## 2. Post lower level plans:
```
curl https://raw.githubusercontent.com/QCAPI-DRIP/DRIP-integration/master/plans/egi_scaling-A-level-1 -o egi_scaling-A-level-1.yml
curl -k -u $USER_USERNAME:$USER_PASSWORD -X POST -H "Content-type: text/plain" --data-binary @egi_scaling-A-level-1.yml $HOST/drip-api/user/v1.0/planner/post/1/egi_scaling-A-level-1/$PLAN_ID

curl https://raw.githubusercontent.com/QCAPI-DRIP/DRIP-integration/master/plans/egi_scaling-B-level-1 -o egi_scaling-B-level-1.yml
curl -k -u $USER_USERNAME:$USER_PASSWORD -X POST -H "Content-type: text/plain" --data-binary @egi_scaling-B-level-1.yml $HOST/drip-api/user/v1.0/planner/post/1/egi_scaling-B-level-1/$PLAN_ID
```
***


## 3. Inspect uploaded plan:
```
curl -k -u $USER_USERNAME:$USER_PASSWORD -X GET $HOST/drip-api/user/v1.0/planner/$PLAN_ID/?format=yml
```
### Documentation
https://qcapi-drip.github.io/DRIP-integration/resource_PlannerController.html#resource_PlannerController_get_GET

***

# Post Plan for EC2 (two VMs)
## 1. Post top level plan:
```
curl https://raw.githubusercontent.com/QCAPI-DRIP/DRIP-integration/master/plans/ec2_2-level-0.yml -o ec2_2-level-0.yml
PLAN_ID=`curl -k -u $USER_USERNAME:$USER_PASSWORD -X POST -H "Content-type: text/plain" --data-binary @ec2_2-level-0.yml $HOST/drip-api/user/v1.0/planner/post/ec2_2-level-0`
```

## 2. Post lower level plan:
```
curl https://raw.githubusercontent.com/QCAPI-DRIP/DRIP-integration/master/plans/ec2_2-level-1.yml -o ec2_2-level-1.yml
curl -k -u $USER_USERNAME:$USER_PASSWORD -X POST -H "Content-type: text/plain" --data-binary @ec2_2-level-1.yml $HOST/drip-api/user/v1.0/planner/post/1/ec2_2-level-1/$PLAN_ID
```

## 3. Inspect uploaded plan:
```
curl -k -u $USER_USERNAME:$USER_PASSWORD -X GET $HOST/drip-api/user/v1.0/planner/$PLAN_ID/?format=yml
```

# Post scaling Plan for EC2 (Set Ohio as site)
## 1. Post top level plan:
```
curl https://raw.githubusercontent.com/QCAPI-DRIP/DRIP-integration/master/plans/ec2_3-level-0.yml -o ec2_3-level-0.yml
PLAN_ID=`curl -k -u $USER_USERNAME:$USER_PASSWORD -X POST -H "Content-type: text/plain" --data-binary @ec2_3-level-0.yml $HOST/drip-api/user/v1.0/planner/post/ec2_3-level-0`
```


## 2. Post lower level plan:
```
curl https://raw.githubusercontent.com/QCAPI-DRIP/DRIP-integration/master/plans/ec2_3A-level-1.yml -o ec2_3A-level-1.yml
curl -k -u $USER_USERNAME:$USER_PASSWORD -X POST -H "Content-type: text/plain" --data-binary @ec2_3A-level-1.yml $HOST/drip-api/user/v1.0/planner/post/1/ec2_3A-level-1/$PLAN_ID


curl https://raw.githubusercontent.com/QCAPI-DRIP/DRIP-integration/master/plans/ec2_3B-level-1.yml -o ec2_3B-level-1.yml
curl -k -u $USER_USERNAME:$USER_PASSWORD -X POST -H "Content-type: text/plain" --data-binary @ec2_3B-level-1.yml $HOST/drip-api/user/v1.0/planner/post/1/ec2_3B-level-1/$PLAN_ID
```

## 3. Inspect uploaded plan:
```
curl -k -u $USER_USERNAME:$USER_PASSWORD -X GET $HOST/drip-api/user/v1.0/planner/$PLAN_ID/?format=yml
```

# Post Plan for VirtualBOX (one VM)

## 1. Post top level plan:
```
curl https://raw.githubusercontent.com/QCAPI-DRIP/DRIP-integration/master/plans/vb-level-0.yml -o vb-level-0.yml
PLAN_ID=`curl -k -u $USER_USERNAME:$USER_PASSWORD -X POST -H "Content-type: text/plain" --data-binary @vb-level-0.yml $HOST/drip-api/user/v1.0/planner/post/vb-level-0`
```

***

## 2. Post lower level plan:
```
curl https://raw.githubusercontent.com/QCAPI-DRIP/DRIP-integration/master/plans/vb-level-1.yml -o vb-level-1.yml
curl -k -u $USER_USERNAME:$USER_PASSWORD -X POST -H "Content-type: text/plain" --data-binary @vb-level-1.yml $HOST/drip-api/user/v1.0/planner/post/1/vb-level-1/$PLAN_ID
```