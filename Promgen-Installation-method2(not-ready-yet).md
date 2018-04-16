# Section 1 - System Components Installation

``` shell
# yum -y install https://centos7.iuscommunity.org/ius-release.rpm
# yum install python36u python36u-devel python36u-setuptools git gcc libxml2-devel libxslt-devel libffi-devel graphviz openssl-devel redhat-rpm-config -y
# easy_install-3.6 pip
# sudo ln -s /usr/bin/python3.6 /usr/bin/python3
# python3 --version
Python 3.6.4
```

# Section 2 - MySQL Database Configurations

``` shell
# sudo vi /etc/yum.repos.d/MariaDB.repo
[mariadb]
name = MariaDB
baseurl = http://yum.mariadb.org/10.1/centos7-amd64
gpgkey=https://yum.mariadb.org/RPM-GPG-KEY-MariaDB
gpgcheck=1
```


# Section 3 - Deploying Promgen Application
``` shell
# pip3 install mysqlclient
# cd ~
# git clone https://github.com/line/promgen.git
# cd ~/promgen
```
# Docker Compose Installation
* [Docker-Compose-Installation](https://github.com/benkungawscert1/Prom/wiki/Docker-Compose-Installation)