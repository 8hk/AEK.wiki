## Connect to the Web Server
- chmod 400 [PRIVATE_KEY_FILE]
- ssh -i "[PRIVATE_KEY_FILE]" [USER]@[SERVER_URL]

## Initial Steps
- sudo apt-get update
- sudo apt-get install apt-transport-https ca-certificates curl gnupg-agent software-properties-common

## Install Docker
- curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
- sudo apt-key fingerprint 0EBFCD88
- sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
- sudo apt-get update
- sudo apt-get install docker-ce docker-ce-cli containerd.io
- sudo docker run hello-world

### Add user to the "docker" group
- sudo usermod -aG docker ${USER}

## Install Docker Compose
- sudo curl -L "https://github.com/docker/compose/releases/download/1.27.4/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
- sudo chmod +x /usr/local/bin/docker-compose
- sudo ln -s /usr/local/bin/docker-compose /usr/bin/docker-compose

## Install Git
- git clone https://github.com/8hk/AEK.git

## Create a ".env" File
Set the following values in the ".env" file:
- SERVER_URL="ec2-54-210-34-38.compute-1.amazonaws.com"
- ELASTIC_SEARCH_SERVICE_URL="search-mentisparchment-6bcdasu7w3et4if2hhutn6iij4.us-east-1.es.amazonaws.com"
- ELASTIC_SEARCH_SERVICE_PORT=443
- ELASTIC_SEARCH_SERVICE_USERNAME=[USERNAME]
- ELASTIC_SEARCH_SERVICE_PASSWORD=[PASSWORD]

## Run Application
- docker-compose up -d

## Other Useful Commands

### Enter Docker Container
#### Get Container Id
- docker ps
#### Enter the Container
- docker exec -it [CONTAINER_ID] bash
OR
- docker exec -it [NAME] bash

(For the Django application, the container name is "djangoapp".)
#### Save Logs
docker-compose logs -f  -t >> mentisparchment_server.log &
