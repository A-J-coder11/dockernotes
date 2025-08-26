1. create a instance (1)
2. install docker 
3. connect the docker instance or ip to the mobex
    in the mobex install 
    
    sudo dnf -y install dnf-plugins-core
    sudo dnf config-manager --add-repo https://download.docker.com/linux/rhel/docker-ce.repo
    sudo dnf install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin -y
    sudo systemctl start docker
    sudo systemctl enable docker
    sudo systemctl status docker

    take root access ( sudo su - ) if you take root access in the conatiner it is a crime

4. docker ps

5. Add normal user to  docker group
    sudo usermod -aG docker ec2-user
    then exit
    after exiting again login 
  
6. docker ps (process id running)
