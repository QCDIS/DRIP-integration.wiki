# Build Dockerfile for single node DRIP

```
$ wget https://raw.githubusercontent.com/QCAPI-DRIP/DRIP-integradation/master/Dockerfiles/PlanProDep/Dockerfile
```
```
$ sudo docker build -t drip .
```

```
$sudo docker run --name drip-inst -p 127.0.0.1:8080:8080 -d drip
```

Wait for about 30s so that all servers come on line and add the default admin account:

```
sudo docker exec -t drip-inst mongo -eval 'db.user.insert({"password":"$2a$10$QdysFgsH0sl6Y4BD84UhGO7yyNfoDPXjjEHkDJ3pX6cRfHDj2Q0BO","roles":["ADMIN"],"username":"admin","accountNonExpired":true,"accountNonLocked":true,"credentialsNonExpired":true,"enabled":true})' localhost/drip
```

if monogDB is not up you'll get this error:

```
warning: Failed to connect to 127.0.0.1:27017, reason: errno:111 Connection refused
```
