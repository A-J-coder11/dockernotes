Docker command and how to create docker images 
1.  create a instance -1 instance
    connect to the mobex server
        -> sudo dnf -y install dnf-plugins-core
        -> sudo dnf config-manager --add-repo https://download.docker.com/linux/rhel/docker-ce.repo
        -> sudo dnf install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin -y
     
     
       -> sudo usermod -aG docker ec2-user 
        (This adds the ec2-user to the docker group, so that the user can run Docker commands without needing sudo.)
      -> exit
      -> docker ps
      -> sudo systemctl start docker
      -> sudo systemctl enable docker
      -> dokcer ps
      # docker ps --> running conatiners
      # AMI = os + configuration(system packages + app runtime + app code + app libraries)
      # image = Bare min os + system packages + app runtime + app code + app libraries
          less cost 
          less boot time
          small size
          less resources
          dynamic resources alocation 
          no need of extra components
          portable
          less secure (but maintainble we can achieve)

    # when you run AMI it is called as server, server is ruuning instance of AMI
    # Conatiner is ruuning instance of image

2.   -> docker images (shows images)
    -> docker pull nginx
    -> docker images


    # Docker hub ( sign in )
    -> docker create nginx (creating image to container)
    -> docker ps 
              (ps means running containers)
    -> docker ps -a 
              (it will show all containers)
    -> docker start <conatiner id >
    -> docker ps 
    (to remove conatiner)
    -> docker rm <container id> 
            it will not remove the running conatainer you need to stop it or forcefully remove it 
    -> docker rm -f  <container id> 

3. to remove without all this 
    -> docker rmi nginx 
              (to remove images)
    -> docker images

4. without pull command you can directly run nginx
    -> docker run nginx (pull image + create container + start container)
    so the conatiner will run in the foreground so we cannot use the terminal it will block the terminal 
    -> docker ps -a
    -> dokcer run -d nginx 
            (detach to the screen)
    -> docker ps

    # so ports are 0 - 65,535
    the host port will be 80 and the nginx port number is 80 
    -> docker run -d -p 80:80 nginx
    -> docker ps
    -> docker run -d -p 80:80 nginx 
                (it will not work bcz the host port is only one)
    -> docker run -d -p 8080:80 nginx 
                (changed the container port and now run t it will work )


    check with http://ip adress in the browser
    we can use so many ports for the coantiner

    -> docker ps -a -q (all containers id)
    -> docker rm -f `docker ps -a -q`   
              (removes all containers)
    -> docker ps

5.    -> docker run -d -p 80:80 --name nginx nginx
      -> dokcer ps 
            (it will show the names which we have added also)

6.  -> docker exec -it nginx bash 
          inside the container
          (executive interactive terminal)
          This drops you inside the Nginx container with a Bash shell, so you can explore the container’s filesystem, logs, configs, etc.
    
     -> cat /etc/nginx/nginx.conf
     -> exit

     # docker container ip adresss
     -> docker inspect nginx
     -> docker logs nginx
      # if you want the full logs u can go inside the conatiner and check the full logs
6. conatiner who will allocate the IP address (docker networking)

7. How can you create custom images to your applications ?

        Dockerfile --> a set of instructions to create customized images

        check dockerfile reference

8.   # 1. FROM
        FROM almalinux:9

        -> docker build -t from:v1 . dot mean current directory
          (run in hthe docker file FROM/)
        -> docker images

      # 2.RUN 
      RUN commands

      RUN instructions configure the image like installing packages, doing some configurations, etc..
      RUN executes at the time of image building
      -> docker build -t run:v1 .
      -> docker images

      # 3.CMD
      you need to us this coomand bcz in kernal u can use systemctl start nginx
      so you need too use this docker file
      CMD ["nginx", "-g", "daemon off;"]  -g will set all the configuartion dir/
      -> cd ../CMD/
      -> cat docker file
      -> cat Dockerfile
          FROM run:v1
          CMD ["nginx", "-g", "daemon off;"]
      -> docker rmi run:v1
      ->  docker images
      -> docker build -t cmd:v1 .
              it will thrw an error 

      ->  cd RUN/
      -> docker build -t run:v1 .
      ->  cd ../CMD/
      -> docker build -t run:v1 .
      -> docker images

      
      CMD
      ===
      CMD executes at the time of conatiner creation i.e at the time of docker run. there should be only one cmd instruction inside Dockerfile

      -> docker run -d cmd:v1
      -> docker 

      -> cd ../COPY/
      -> docker build -t copy:v1 .
      -> docker ps
      -> docker rm -f `docker ps -a -q` 
              removing all the docker files
      -> docker run -d -p 80:80 --name copy copy:v1
      -> docker ps
      -> http://<ip adress>
       
        COPY
        ====
      it copies the code from local to the container
      
        ADD
        ====
        COPY and ADD both copies the code from local to container but it ahs the two more advantages

        1. it can directly fetch the file from the internet
        2. it csn directly untar the file into container


         -> git pull
         -> docker rm -f add
         -> docker build -t add:v1 .
         -> docker run -d -p 80:80 --name add add:v1


           ->docker exec -it add bash
           -> cd /usr/share/nginx/html/
           ->ls -l 
           ->cat index.html




