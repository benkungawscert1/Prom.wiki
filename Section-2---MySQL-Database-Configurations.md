<a href="https://github.com/benkungawscert1/Prom/wiki/Promgen-Installation-method---binary"><img src="https://github.com/benkungawscert1/webhook1/blob/master/home.png" align="top" height="18" width="18">Promgen</a>

#### [Section 1 - System Components Installation](https://github.com/benkungawscert1/Prom/wiki/Section-1---System-Components-Installation)
####  [Section 2 - MySQL Database Configurations](https://github.com/benkungawscert1/Prom/wiki/Section-2---MySQL-Database-Configurations)
####  [Section 3 - Deploying Promgen Application](https://github.com/benkungawscert1/Prom/wiki/Section-3---Deploying-Promgen-Application)
####  [Section 4 - Web Server Deployment](https://github.com/benkungawscert1/Prom/wiki/Section-4---Web-Server-Deployment)
####  [Section 5 - Promgen Worker](https://github.com/benkungawscert1/Prom/wiki/Section-5-Promgen-Worker)
####   [Section 6 - Promgen Login](https://github.com/benkungawscert1/Prom/wiki/Section-6---Promgen-Login)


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

#### [ [Section 1 - System Components Installation](https://github.com/benkungawscert1/Prom/wiki/Section-1---System-Components-Installation) | Next--> [Section 3 - Deploying Promgen Application](https://github.com/benkungawscert1/Prom/wiki/Section-3---Deploying-Promgen-Application) ]
