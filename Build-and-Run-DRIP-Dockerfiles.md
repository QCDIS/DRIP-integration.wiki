# Build and deploy DRIP 

## 1. Download the docker and docker-composer files
```
wget https://github.com/QCAPI-DRIP/DRIP-integration/archive/0.2.4.zip

```
## 2. Unzip the archive  
```
unzip 0.2.4.zip
```
## 3. Go into the 0.2.4/Dockerfiles folder 
```
cd DRIP-integration-0.2.4/Dockerfiles
```

## 6. Start the services with docker swarm 
```
docker stack deploy -c docker-compose.yml drip 
```

DRIP should be running in http://localhost:8080/drip-api/. You can check https://localhost:8080/drip-api/manager/v1.0/user/ids for the existing users

The default username and password are: 'admin', 'admin'