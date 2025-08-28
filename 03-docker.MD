1. LABEL
    -> docker build -t label:v1 .
    -> docker images


    how to filter if there are hundered of images in docker
    -> docker images --filter "label=COURSE=DevOps"
    
    docker home directory -- /var/lib/docker

    ->  docker push URL/username/image-name:version
    ->  docker push docker.io/joindevops/label:v1
        both are same

        to push images to the docker hub
    -> docker login
    -> docker login -u joindevops
    -> docker images
    -> docker push label:v1 it will not get pushed 
    -> docker tag label:v1 join devops/label:v1
    -> docker images


2. EXPOSE
   go to the expose folder and check it 
  -> ~/dockerfiles $ cd RUN
  -> docker build -t run:v1 .
  -> $ cd ../EXPOSE
  ->  $ docker build -t anandj9949/expose:v1 .
  -> $ docker inspect anandj9949/expose:v1
  -> docker images
  -> docker push anandj9949/expose:v1

3. ENV
      -> cd ENV
      -> docker build -t anandj9949/env:v1 .
      -> docker images
      -> docker run -d anandj9949/env:v1
      -> docker ps  there is no conatiner init 
      -> docker ps -a
      CMD ["sleep", "1000"] (if you give this command it will it show the containers)
      git pull
      -> docker build -t anandj9949/env:v1 .
      -> docker run -d anandj9949/env:v1
      -> docker ps --show container id now
      -> docker exec -it d92d9a06bd46 bash
      -> env

4. ENTRYPOINT 
    CMD instructions can be overridden
    we cant overide ENTRYPOINT, if we try to do it will override

    we can use combination of CMD and ENTRYPOINT for better results, ENTRYPOINTS will have command
    default args can be supplied by CMD

    you  can always override default args through command line

    -> check the ENTRYPOINT code
    -> docker build -t entry:v1 .
    -> docker run entry:v1 ping google.com
    -> docker ps
    -> docker ps -a
    -> docker ps -a --no-trunc


5. USER
    the root access is not given to any bcz the all the conatiners can be changes so there should be no root access
    -> ~/dockerfiles/USER ]$ docker build -t user:v1 .
    -> docker images
    -> docker run -d user:v1
    -> docker exec -it e4 bash
    this is very imp bcz without using the root user
    -> exit

6. WORKDIR
    -> check the docker file 
    -> docker build -t user:v1 . 
          it will not print the the text there
    -> docker build -t workdir:v1  --no-cache --progress=plain .
    -> docker run -d workdir:v1
    -> docker exec -it 56f bash
        ->pwd
        -> ls -l
        -> cat hello.txt

7. ARG
    ARG is build time variable, they cant be accessed inside the container. ENV can be accessed build time
    and then inside container also 
    ARG can be overriden

    in an exceptional case ARG can be the first instruction to supply version to the base OS in FROM, 
    you can use that version after FROM instruction

    How can you use ARG inside the container
    -> docker build -t arg:v1 .
    -> docker build -t arg:v1 --progress=plain --no-cache --build-arg trainer=anand .
    -> docker build -t arg:v1 --progress=plain --no-cache --build-arg version=8 .
    -> docker run -d arg:v1
    -> docker exec -it <docker id first e letters> bash
          env
          exit 

8. ONBUILD
    while devopling some images you can put some conditions while others are using your images

    -> cd ONBUILD
    docker build -t arg:v1 --progress=plain --no-cache .
    cd test
    ls -l
    docker build -t onbuild-test:v1 --progress=plain --no-cache .
    it will failed index.html so you need to create that index.html inorder to use it not nginx
    docker build -t onbuild-test:v1 --progress=plain --no-cache .
    docker run -d -p 80:80 onbuild-test:v1
