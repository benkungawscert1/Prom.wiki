<a href="https://github.com/benkungawscert1/Prom/wiki/Promgen-Installation-method---binary"><img src="https://github.com/benkungawscert1/webhook1/blob/master/home.png" align="top" height="18" width="18">Promgen</a>

#### [Section 1 - System Components Installation](https://github.com/benkungawscert1/Prom/wiki/Section-1---System-Components-Installation)
####  [Section 2 - MySQL Database Configurations](https://github.com/benkungawscert1/Prom/wiki/Section-2---MySQL-Database-Configurations)
####  [Section 3 - Deploying Promgen Application](https://github.com/benkungawscert1/Prom/wiki/Section-3---Deploying-Promgen-Application)
####  [Section 4 - Web Server Deployment](https://github.com/benkungawscert1/Prom/wiki/Section-4---Web-Server-Deployment)
####   <img src="https://github.com/benkungawscert1/webhook1/blob/master/point_images.png" align="top" height="18" width="18"></a> [Section 5 - Promgen Worker](https://github.com/benkungawscert1/Prom/wiki/Section-5-Promgen-Worker)
####   [Section 6 - Promgen Login](https://github.com/benkungawscert1/Prom/wiki/Section-6---Promgen-Login)

# Section 5 Promgen Worker
# Docker Installation 

``` shell
# wget -qO- https://get.docker.com/ | sh
# sudo usermod -aG docker $(whoami
# sudo systemctl enable docker.service
# sudo systemctl start docker.service
# systemctl status docker.service
# docker --version
Docker version 18.04.0-ce, build 3d479c0
```
# Redis
``` shell
# mkdir -p ~/redis ~/redis/data
# cd  ~/redis/data
# docker run --name redis -p 6379:6379 -v $PWD/data:/data  -d redis:3.2 redis-server --appendonly yes
# docker ps
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS                    NAMES
b4ff71108806        redis:3.2           "docker-entrypoint.s…"   44 seconds ago      Up 41 seconds       0.0.0.0:6379->6379/tcp   redis

# firewall-cmd --permanent --add-port=6379/tcp
# firewall-cmd --reload
```

# Celery Worker 

``` shell
# vi /etc/supervisord.conf
[program:celery]
command=/usr/bin/celery -A promgen worker -l info --queue localhost
# sudo systemctl restart supervisord
``` 
# [DEBUG]DO NOT PERFORM FOLLOWING COMMAND
``` shell
# celery -A promgen worker -l info --queue localhost
# celery -A promgen worker -l info --queue 10.16.1.100,celery
# celery -A promgen worker -l info --queue 10.16.1.100

```
# Celery Worker is responsible  following tasks
```
[tasks]
  . promgen.celery.debug_task
  . promgen.prometheus.reload_prometheus
  . promgen.prometheus.write_config
  . promgen.prometheus.write_rules
  . promgen.prometheus.write_urls
  . promgen.tasks.send_notification

```