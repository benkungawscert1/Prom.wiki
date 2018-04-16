# PromGen
``` shell
# yum install python36u python36u-devel python36u-setuptools git gcc libxml2-devel libxslt-devel libffi-devel graphviz openssl-devel redhat-rpm-config -y
# git clone https://github.com/line/promgen.git
```
# Docker Compose Installation
[Docker-Compose-Installation](https://github.com/benkungawscert1/Prom/wiki/Docker-Compose-Installation)
``` shell
# cd ~/promgen/
# docker-compose up -d
```

# Docker 
* [Ref Docker Compose](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-compose-on-centos-7)
## Docker Installation 

``` shell
# wget -qO- https://get.docker.com/ | sh
# sudo usermod -aG docker $(whoami
# sudo systemctl enable docker.service
# sudo systemctl start docker.service
# systemctl status docker.service
# docker --version
Docker version 18.04.0-ce, build 3d479c0
```
## Docker Compose Installation 
``` shell
# sudo yum install epel-release
# sudo yum install -y python-pip
# sudo pip install docker-compose
# sudo yum upgrade python*
# docker-compose --version
docker-compose version 1.21.0, build 5920eb0
```

