from scratch

1. create a instance
2. create a root acess
3. check the space for images running beause they need space
4. if theres is no space create it and check it 
5. run the command for all the componeents
6. then the images are created 
      for images of components
      docker build -t anandj9949/mongodb:v1 .
      docker build -t anandj9949/mysql:v1 .
      docker build -t anandj9949/redis:v1 .
7. then again make a command to create conatiners
      -> docker compose up -d
      -> docker ps
      -> docker network inspect project2




#################################################

1. pushing to dokcer hub all 
    for i in $(ls -d */); do cd $i; name=$(basename "$i"); docker build -t anandj9949/$name:v1 . ; docker push anandj9949/$name:v1 ; cd .. ; done

  -v host-dir:container-dir
  /usr/share/nginx/html ---> nginx html directory

  un-named/un-managed volumes
  if we create a dir and mange them they are un-named / un-managed volumes
  if docker create volumes and manages they are named/managed volumes

  stateless vs stateful
  =====================
  WEB tier , APP tier , DB tier
  where data is imp is called stateful applications..
  
  volumes should be created to stateful apps. databases store the actual data is host directories, while rendering for user it will shows tables and collections

  how to create volumes
  -> docker volumes
  -> docker volume create mginx
  -> docker volumes ls
  -> docker inspect nginx
        it will store in volumes folder /var/lib/dokcer/volumes/nginx/_data


-> docker run -d -v nginx:/usr/share/nginx/html -p 80:80 nginx
-> docker exec -it a6 bash
-> cd /usr/share/nginx/html/
-> echo "hello" > hello.html
    <ip address>/hello.html
-> docker rm -f a6
-> sudo su -
-> cd /var/lib/docker/volumes/nginx/_data
-> ls -l
    yo u will see hello.html
-> exit
-> docker run -d -v nginx:/usr/share/nginx/html -p 80:80 nginx


      Use named volumes for important, persistent data (databases, logs, uploads).
      Use anonymous volumes for throwaway or ephemeral data (build caches, temp dirs).


 services:
  db:
    image: mysql:8.0
    volumes:
      - my_db_data:/var/lib/mysql
      named volumes

volumes:
  my_db_data:

-----------------------

services:
  app:
    image: node:18
    volumes:
      - /usr/src/app/node_modules

      -unanmed


3.   where to store data and and mount them      
    check yaml files volumes and mounting them

    -> docker rmi `docker images -a -q`
            Is used to remove all the docekr images
            -> check if the docker images is hosted in the docker hub
            -> docker compose up -d
            -> docker compose down
                  run again afer del they will run 
            

4. To optmize the application 
    -> apline version 
    -> docker build -t anandj9949/catlogue:v1 .
    -> docker push anandj9949/catalogue:v1
    -> docker compose up -d
          it will recreate it and the size of the dokcer is will reduce and it will run faster


  alpine create  user and group   
  catalogue dockerfile - 2nd line add this     
  -> RUN addgroup -S project1 && adduser -S project1 -G project1
  7th line
  -> RUN chown -R project1:project1 /opt/server
  -> USER project1  //10th line
  -> git pull and push

  -> docker build -t anandj9949/catlogue:v1 .
  -> dokcer compose up -d


  <!-- multi stage builds  -->
      it is used to keep multiple Dockerfile in a single Dockerfile, one Dockerfile we can use it as a builder, another Dockerfile we can use it as a final image, we can copy what we want from the builder to final image. this reduces memory and the unnecessary installations

        FROM node:20-alpine3.21 AS builder
        WORKDIR /opt/server
        COPY package.json .
        COPY *.js .
        RUN npm install


        FROM node:20-alpine3.21 AS builder                  docker images catalogue 161 mb decreased
        RUN addgroup -S project1 && adduser -S project1 -G project1
        ENV MONGO="true" \
            MONGO_url="mongodb://mongodb:27017/catalogue"
        WORKDIR /opt/server
        USER project1
        COPY --from=builder /opt/server /opt/server
        CMD ["node", "server.js"]

      -> git commit / git pull
      -> docker build -t anandj9949/catalogue:v1 .
      -> docker images
      -> Docker compose up -d
    -> docker exec -it catalogue sh  
        ls -l


  <!-- optimize docker layers -->

      USER
      -> cd user
      -> docker build -t anandj9949/user/:v1 --progress=plain --no-cache .

      -> cd user
      -> DOCKER_BUILDKIT=0 docker build -t anandj9949/user:v1 --no-cache .


<!-- docker best pratices -->

