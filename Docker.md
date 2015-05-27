# Installation

    sudo apt-get install apt-transport-https
    sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 36A1D7869245C8950F966E92D8576A8BA88D21E9
    sudo sh -c "echo deb https://get.docker.com/ubuntu docker main > /etc/apt/sources.list.d/docker.list"
    sudo apt-get update
    sudo apt-get install lxc-docker

Test if it worked

    sudo docker run -i -t ubuntu /bin/bash
    exit

Add user to docker group such that they do not need root privileges to run docker

    sudo gpasswd -a ${USER} docker
    sudo service docker restart

X11

    docker run --rm -it -e DISPLAY=`/sbin/ip route|awk '/default/ { print  $3}'`:13.0 -v /tmp/.X11-unix:/tmp/.X11-unix -v $HOME/.Xauthority:/home/anduril/.Xauthority --net=host cfrech/anduril

Install locales (add to dockerfile)

    sudo locale-gen de_AT
    sudo locale-gen de_AT.UTF-8
    sudo locale-gen en_US
    sudo locale-gen en_US.UTF-8
    sudo update-locale

Set locale in Debian-based docker

    FROM debian:7.8
    RUN localedef -c -i en_US -f UTF-8 en_US.UTF-8
    ENV LANG en_US.UTF-8

# Administration

Garbage collection

    docker rm $(docker ps -aq -f status=exited)    
    docker rmi $(docker images -q -f dangling=true)

Image tree to see how images are related

    docker images --tree

# Docker registry

Start registry daemon on biowaste, mount synology directory into conainer where images will be stored

    docker run -d -p 5000:5000 -v /data_synology/docker/registry/:/tmp/registry-dev registry:2.0

Re-tag existing image (or create new one with hostname in its name)

    docker tag cfrech/anduril-rseqc biowaste:5000/anduril/rseqc

Push image to registry

    docker push biowaste:5000/anduril/rseqc

Check if images is in registry

    curl -v -X GET http://biowaste:5000/v2/anduril/rseqc/tags/list

On servers OTHER than biowaste, grant insecure access to this registry
Edit /etc/init.d/docker and add the following to DOCKER_OPTS=

    DOCKER_OPTS=--insecure-registry=biowaste:5000

Restart docker service after change to config file, restart anduril container

    sudo service docker restart
    cd /data_synology/anduril/docker-images/anduril-master
    sh rebuild-biohazard.sh