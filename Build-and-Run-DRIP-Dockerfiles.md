# Build Dockerfile for single node DRIP

```
$ wget https://raw.githubusercontent.com/QCAPI-DRIP/DRIP-integradation/master/Dockerfiles/PlanProDep/Dockerfile
```
```
$ sudo docker build -t drip .
```

```
$sudo docker run --name drip-inst -p 8080:8080 -d drip
```
