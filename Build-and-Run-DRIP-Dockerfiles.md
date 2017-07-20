# Build and deploy DRIP 

## 1. Download the docker and docker-composer files
```
wget https://github.com/QCAPI-DRIP/DRIP-integradation/releases/download/0.2/Dockerfiles.tar.gz

```
## 2. Untar the archive  
```
tar -xzvf Dockerfiles.tar.gz
```
## 3. Go into the Dockerfiles folder 
```
cd Dockerfiles
```
## 4. Modify the env_file 
Set the URL and keystorePass of you own keystore to enable ssl. Details on to create a keystore can be found [here](https://tomcat.apache.org/tomcat-7.0-doc/ssl-howto.html). The file looks like this: 
```
keystorePass=password2
KEYSTORE_URL=https://github.com/QCAPI-DRIP/DRIP-integradation/blob/master/conf/keystore.tar.gz?raw=true
```

## 5. Build the services
```
docker-compose build
```

## 6. Start the services
```
docker-compose up -d
```

DRIP should be running in https://localhost:8443/drip-api/. You can check https://localhost:8443/drip-api/manager/v1.0/user/ids for the existing users