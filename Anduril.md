# Installation inside docker

Startup base image

    docker run -it ubuntu /bin/bash

Following https://code.google.com/p/anduril/wiki/CloningAnduril

    echo 'deb http://csbl.fimm.fi/linux/ binary/' > /etc/apt/sources.list.d/anduril.list 
    wget http://csbl.fimm.fi/linux/anduril_pub.gpg -O - | apt-key add -
    sudo apt-get update
    sudo apt-get install anduril-local-installer

    anduril-source-install
    anduril-source-update
    anduril-local-enable
    source /root/.bashrc

Exit docker and create image from container. Note container ID from command prompt
exit

    docker commit <containerid> cfrech/anduril:base

Test newly created image

    docker run --rm -it cfrech/anduril:base /bin/bash
    anduril run --help
    exit

# Documentation

Anduril API documentation

    https://bitbucket.org/anduril-dev/anduril
