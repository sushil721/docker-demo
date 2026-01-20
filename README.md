# Docker Read getting started (Codes are in master branch)

### Docker setup Documentation
For further reference, please consider the following sections:

* Add port in properties file.
```bash
server.port=8080
```

* Dockerhub openJDK link for Dockerfile: [https://hub.docker.com/_/eclipse-temurin](https://hub.docker.com/_/eclipse-temurin)

* Create Dockerfile in project main directory
```bash
FROM eclipse-temurin:25
LABEL maintainer="sushilgiacr@gmail.com"
WORKDIR /app
COPY target/docker-demo-0.0.1-SNAPSHOT.jar /app/docker-demo.jar
ENTRYPOINT ["java", "-jar", "docker-demo.jar"]
```

* Create Docker image (Open Docker Desktop and cmd) :
```bash
docker build -t docker-demo .
```
** Note : here . (dot) means current working directory where Dockerfile exist.

** create image with tag name 
```bash
docker build -t docker-demo:1.0.RELEASE
```


* Check created image
```bash
docker images
```

* Docker image run :
```bash
docker run -p 8080:8080 docker-demo:latest
```

**Note: 8080:8080 -> first to access, 2nd to run docker container. eg,

```bash
docker run -p 8081:8080 docker-demo:latest
```
** We can access with http://localhost:8081/api/ping

* Check Running containers
```bash
docker ps
```

* Run container in Detached-mode (-d) (in background). Ctrl+C will not terminate our service.
```bash
docker run -p 8081:8080 -d docker-demo:latest
```
**Note: It will give us image ID: 3409e6ebe84740b419982c77124d45ac50effaab8c25da9cdac727ad23fcda71

* Check detached-mode running application log.
```bash
docker logs -f 3409
```
**Note: 3409 is first 4 digit of running id of above container.

* Stop running docker container:
```bash
docker ps
docker stop 3409
```

## Push docker image from local machine to dockerhub.
* Docker Hub : [https://hub.docker.com/]()
* [https://hub.docker.com/repositories/sushilgiacr]()
* Dockerhub login through command prompt.
```bash
docker login
```

* Create local repository tag.
```bash
docker tag docker-demo:1.1.RELEASE sushilgiacr/docker-demo:1.1.RELEASE
```

* Push local repository tag to dockerhub.
```bash
docker push sushilgiacr/docker-demo:1.1.RELEASE
```

* Pull dockerhub repository tag to local docker desktop.
```bash
docker pull sushilgiacr/docker-demo:1.1.RELEASE
```

* Run Pulled docker image 
```bash
docker run -p 8081:8080 sushilgiacr/docker-demo:1.1.RELEASE
```

* Check its running........
[http://localhost:8081/api/ping]()

## Install mysql/mariaDB
* MariaBD Dockerhub : [https://hub.docker.com/_/mariadb]()
* MySQL Dockerhub : [https://hub.docker.com/_/mysql]()
* install mysql : ```docker pull mysql```
* Run Mysql :
```bash
docker run -p 3307:3306 --name localhost -e MYSQL_ROOT_PASSWORD=root -e MYSQL_DATABASE=employee_db -e MYSQL_USER=sushil -e MYSQL_PASSWORD=sushil -d mysql:latest
```
* Check logs : ``` docker logs -f <fist-4-digit-of-container-id> ```

* Run mysql bash console: ``` docker exec -it localhost bash ```

* Connect MySQL : ``` mysql -u sushil -p ```

* Show Database : ``` show databases; ```

* Run SQL Query....!!
