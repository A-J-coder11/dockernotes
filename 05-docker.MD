Networking
docker has 2 types of networking
1.Hosted
2.Bridge

-> docker network ls
    bridge is default
    NETWORK ID     NAME       DRIVER    SCOPE
    fd9b6098a31f   bridge     bridge    local
    7d5e809bde78   host       host      local
    6eb57af753a4   none       null      local


but we have created
-> docker network create project2
    
    NETWORK ID     NAME       DRIVER    SCOPE
    fd9b6098a31f   bridge     bridge    local
    7d5e809bde78   host       host      local
    6eb57af753a4   none       null      local
    5f25b802009c   project2   bridge    local


-> docker network ls


-> cd project2-docker/

-> ls -l

-> docker login

-> docker login -u anandj9949

-> for i in cart catalogue mongodb mysql shipping user redis payment frontend; do cd $i; docker build -t anandj9949/$i:v1 . ; docker push anandj9949/$i:v1 ; cd .. ;done


# Docker compose
it is command line tool where  we can define containers as services

dockr compose is a command line tool to manage multi container applications, we can define all the conatiners as services, create dependencies between them, start them at once, stop them at once

docker run -d --name --mongodb --network proejct2 anandj9949mongodb:v1
in Ansible
ansible -i catalogue.twous.sbs, -m dnf -a "name=nginx state=installed"



1. compose-docker.yaml
    -> read the file and imp thing in spaces are very imp imp imp 
    -> git pull
    -> docker compose up -d / this will create the docker containers 
    Pulls images from Docker Hub (if they exist there and are public)
    Builds images (if you specify build: instead of image:).
    Creates + runs containers based on your services: definition.
    -> docker ps


2. rabbitmq
    -> check yaml file
    -> docker compose up -d

3. payment 
  check payemnt file docker file
    -> docker build -t anandj9949/payment:v1 . //to build the image
    -> check yaml for payment
    -> docker compose up -d
    -> docker ps





developers provides sql file if there is any changes in DB strture, by mistake 2 developers created same sql files with different names, one sql files is created the table and inserted the data another sql file drop the table, recreated but didnot inserted the data. so we lost data in the DB . this happend in DEV environment. but it became a big issue escalated