
use docker official images
create a repository --- project2-docker
cd project2-docker
git init
git branch -M main
git remote add origin <repository>







1. If you are a new instances
    first install the docker and folow all the step and take root access istead of using of sudo
    sudo dnf -y install dnf-plugins-core
    sudo dnf config-manager --add-repo https://download.docker.com/linux/rhel/docker-ce.repo
    sudo dnf install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin -y
    sudo systemctl start docker
    sudo systemctl enable docker
    sudo systemctl status docker


downlaod the catalogue script 
  https://roboshop-artifacts.s3.amazonaws.com/catalogue-v3.zip
  now copy the db script directly to the docker file it will run it 
  -> check the file
  -> git add. ; git commit -m "docker" ; git push origin main

2. monodb
    ~/project2-docker/mongodb 
        -> docker build -t mongodb:v1 .
        -> docker images
        -> docker run -d --name mongodb mongodb:v1
        -> docker ps
        CONTAINER ID   IMAGE        COMMAND                  CREATED          STATUS          PORTS       NAMES
        a9ddf17c241a   mongodb:v1   "docker-entrypoint.s…"   11 seconds ago   Up 10 seconds   27017/tcp   mongodb

3. catalogue 
      then i run i had problem of diskspace 
Grow partition 4 to full 100G
      -> sudo growpart /dev/nvme0n1 4
Resize the physical volume (LVM)
      -> sudo pvresize /dev/nvme0n1p4
Extend /var logical volume (+60G → total ~62G)
      -> sudo lvextend -L +60G /dev/RootVG/varVol
      -> sudo xfs_growfs /var
Extend / root logical volume (+20G → total ~26G)
      -> sudo lvextend -L +20G /dev/RootVG/rootVol
      -> sudo xfs_growfs /
Verify new sizes
      df -h


growpart → grow partition to full disk.

pvresize → tell LVM about the new size.

lvextend → give more space to logical volumes (/var, /).

xfs_growfs (or resize2fs) → resize filesystem to use new LV size.

df -h → confirm


3. catalogue


    -> docker build -t catalogue:v1 .
    -> docker images
    -> docker run -d --name catalogue catalogue:v1
    -> docker ps
    -> docker exec -it catalogue bash
        curl http://localhost:8080/health
        {"app":"OK","mongo":false}
    -> docker logs catalogue
    -> ifconfig
        you will have a deafult bridge of the docker so ..
    -> docker inspect mongodb
        "Gateway": "172.17.0.1",
        "IPAddress": "172.17.0.2",
    -> docker inspect catalogue
        "Gateway": "172.17.0.1",
        "IPAddress": "172.17.0.3",

    -> docker netwrok
    -> docker network ls
    -> docker network create project2 // project2 name is bridge we are building
    -> docker network disconnect bridge catalogue
    -> docker network disconnect bridge mongodb
    -> docker network ls
    -> docker network connect project2 mongodb
    -> docker network connect project2 catalogue

    -> docker inspect mongodb
          "Gateway": "172.18.0.1",
          "IPAddress": "172.18.0.2"
    -> docker inspect catalogue
          "Gateway": "172.18.0.1",
          "IPAddress": "172.18.0.3"


    -> docker exec -it catalogue bash
    ->  curl localhost:8080/health

    {"app":"OK","mongo":true}

    network is build and connected


docker have 2 types of networks, bridge and host. host means directly host network. bridge means docker create sepearate networks interface and assign the IP adress to containers

docker dafault bridge network cant communicate between containers, docker always suggest to create custom bridge network


4. REDIS
      instead of creating the redis we can directly run it in the and we have create DNS

     ->  docker run -d --name redis --network project2 redis:7
     -> docker ps
      thereis no image in the local it will pull directly from the hub


5.USER

    download file https://roboshop-artifacts.s3.amazonaws.com/user-v3.zip
    -> study the file and changes made 
    -> cd user
    -> docker build -t user:v1 .
    -> docker run -d --name user --network project2 user:v1
    -> docker ps
    -> docker exec -it user bash
    -> curl localhost:8080/health
          {"app":"OK","mongo":true}   
          bridge is connected


6. CART

      -> cd cart
      -> docker build -t cart:v1 .
      -> docker run -d --name cart --network project2 cart:v1
      -> docker ps
      -> docker exec -it cart bash
      -> curl localhost:8080/health
          {"app":"OK","redis":true}


7. MYSQL

    study the script
    -> cd mysql
    -> docker build -t mysql:v1 .
    -> docker run -d --name mysql --network project2 mysql:v1
    -> docker ps
    -> docker exec -it mysql bash
    -> curl localhost:8080/health
        {"app":"OK","redis":true}



7. SHIPPING

    study the script
    -> cd shipping
    -> docker build -t shipping:v1 .
    -> docker run -d --name shipping --network project2 shipping:v1
    -> docker ps
    -> docker exec -it shipping bash
    -> curl localhost:8080/health
    


