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

# sudo yum install MariaDB-server MariaDB-devel MariaDB-client -y
# systemctl start mariadb
# sudo systemctl enable mariadb
# systemctl status  mariadb

# sudo mysql_secure_installation

# mysql -u root -p
Enter password:
Welcome to the MariaDB monitor.  Commands end with ; or \g.
Your MariaDB connection id is 11
Server version: 10.1.32-MariaDB MariaDB Server

Copyright (c) 2000, 2018, Oracle, MariaDB Corporation Ab and others.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

MariaDB [(none)]> CREATE DATABASE promgen;
Query OK, 1 row affected (0.00 sec)

MariaDB [(none)]> quit
```


# Section 3 - Deploying Promgen Application
``` shell
]# pip3 install mysqlclient
Collecting mysqlclient
  Using cached mysqlclient-1.3.12.tar.gz
Installing collected packages: mysqlclient
  Running setup.py install for mysqlclient ... done
Successfully installed mysqlclient-1.3.12

# cd ~
# git clone https://github.com/line/promgen.git
# cd ~/promgen
```
# Docker Compose Installation
* [Docker-Compose-Installation](https://github.com/benkungawscert1/Prom/wiki/Docker-Compose-Installation)