
# Docker Commands:

### Run a Docker image from a docker hub and from a Docker hub Repository 
    docker run -p 5000:5000 sandeepraidu/todo-rest-api-h2:1.0.0.RELEASE

### How to login to Docker from CMD
    cmd> Docker login 
    username: Docker hub user name
    Password : Docker hub password


### Run a Docker container in detached mode to run multiple containers	
    docker run -p 5000:5000 -d sandeepraidu/todo-rest-api-h2:1.0.0.RELEASE
	
### Look at the Docket Container logs	
    Docker logs "Actual Container-id"
	
### Look at the Docket Container logs and Tail when its running 	
    Docket logs -f "Actual Container-id"
	
	
### To list all Running Containers & All those are exited/stopped	
    Docker Container ls & docker container ls -a



	
### To list all Downloaded Docker images in local	
    Docker Images


### How to remove docker image
    docker rmi image image-id


	
### To Stop Container	
    Docker Container stop "Actual Container-id"



### Build Docker File
	Go to project location 
	docker build -t sandeepraidu/hello-world-rest-api:dockerfile3 .
	docker run -p 8080:8080 -d  sandeepraidu/hello-world-rest-api:dockerfile3


	
### push image to Docker Hub	

     pre-req Create a Dockerhub Repo
     docker login
     docker push sandeepraidu/hello-world-rest-api:0.0.1.version


### Push image to AZURE Container Registry

pre-req Create a Registry 

     Docker login LoginServername
     username
     password

     docker tag hello-world <login-server>/hello-world:v1
     docker push <login-server>/hello-world:v1



### Sample DockerFile for Python Azure function app


    FROM mcr.microsoft.com/azure-functions/python:3.0-python3.6
    ENV host:logger:consoleLoggingMode=always
    COPY . /home/site/wwwroot
    RUN cd /home/site/wwwroot && pip install -r requirements.txt


### Sample DockerFile for Python Azure function app 2 with Env

    FROM  mcr.microsoft.com/azure-functions/python:3.0-python3.8
    ENV host:logger:consoleLoggingMode=always
    ENV AZURE_CLIENT_ID=$
    ENV AZURE_CLIENT_SECRET=
    ENV AZURE_KEYVAULT_NAME=
    ENV AZURE_TENANT_ID=
    ENV Database=
    ENV Driver=
    ENV Server=
    ENV table=
    COPY . /home/site/wwwroot
    RUN apt-get install -y unixodbc-dev
    RUN apt-get install -y python-pip
    RUN cd /home/site/wwwroot && pip install -r requirements.txt



















