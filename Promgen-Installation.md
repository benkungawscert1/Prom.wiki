# PromGen
``` shell
# yum install python36u python36u-devel python36u-setuptools git gcc libxml2-devel libxslt-devel libffi-devel graphviz openssl-devel redhat-rpm-config -y
# git clone https://github.com/line/promgen.git
```
# Docker
## Docker Installation 
* [Ref Docker Compose](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-compose-on-centos-7)
``` shell
# wget -qO- https://get.docker.com/ | sh
# sudo usermod -aG docker $(whoami
# sudo systemctl enable docker.service
# sudo systemctl start docker.service
# systemctl status docker.service
● docker.service - Docker Application Container Engine
   Loaded: loaded (/usr/lib/systemd/system/docker.service; enabled; vendor preset: disabled)
   Active: active (running) since Tue 2018-04-17 03:59:51 CST; 10s ago
     Docs: https://docs.docker.com
 Main PID: 2949 (dockerd)
   Memory: 37.7M
   CGroup: /system.slice/docker.service
           ├─2949 /usr/bin/dockerd
           └─2954 docker-containerd --config /var/run/docker/containerd/conta...

Apr 17 03:59:48 promgen19 dockerd[2949]: time="2018-04-17T03:59:48+08:00" le..."
Apr 17 03:59:48 promgen19 dockerd[2949]: time="2018-04-17T03:59:48+08:00" le...d
Apr 17 03:59:48 promgen19 dockerd[2949]: time="2018-04-17T03:59:48.887279700..."
Apr 17 03:59:48 promgen19 dockerd[2949]: time="2018-04-17T03:59:48.893649500..."
Apr 17 03:59:50 promgen19 dockerd[2949]: time="2018-04-17T03:59:50.531658200..."
Apr 17 03:59:51 promgen19 dockerd[2949]: time="2018-04-17T03:59:51.669017400..."
Apr 17 03:59:51 promgen19 dockerd[2949]: time="2018-04-17T03:59:51.749400400...e
Apr 17 03:59:51 promgen19 dockerd[2949]: time="2018-04-17T03:59:51.750572600..."
Apr 17 03:59:51 promgen19 dockerd[2949]: time="2018-04-17T03:59:51.853769400..."
Apr 17 03:59:51 promgen19 systemd[1]: Started Docker Application Container ...e.
Hint: Some lines were ellipsized, use -l to show in full.
# docker --version
Docker version 18.04.0-ce, build 3d479c0
```
## Docker Compose Installation 
``` shell
```

