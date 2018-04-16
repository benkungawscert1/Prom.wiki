# Installation of Git, Python 3.6 and All Requirements
``` shell
# yum install python36u python36u-devel python36u-setuptools git gcc libxml2-devel libxslt-devel libffi-devel graphviz openssl-devel redhat-rpm-config -y

```
# Clone the Git Repository
``` shell
# cd ~/promgen
# git clone https://github.com/line/promgen.git
```
# Docker Compose Installation
* [Docker-Compose-Installation](https://github.com/benkungawscert1/Prom/wiki/Docker-Compose-Installation)

# Run Promgen with docker-compose
``` shell
# mkdir -p ~/.config/promgen
# chmod 777 ~/.config/promgen
# cd ~/.config/promgen/
# touch CELERY_BROKER_URL
# chmod 777 CELERY_BROKER_URL
# echo 'redis://localhost:6379/0' >CELERY_BROKER_URL
# touch CELERY_BROKER_URL
# touch DATABASE_URL
# chmod 777 DATABASE_URL
# echo 'mysql://promgen:promgen@127.0.0.1/promgen' > DATABASE_URL

# cd ~/promgen/
# touch docker-compose-aceredc.yml
# chmod 777 docker-compose-aceredc.yml

# cd ~/promgen/
# docker-compose  -f docker-compose-aceredc.yml up -d
Creating promgen_blackbox_1 ... done
Creating promgen_mysql_1    ... done
Creating promgen_redis_1    ... done
Creating promgen_base_1     ... done
Creating promgen_web_1      ... done
Creating promgen_alertmanager_1 ... done
Creating promgen_prometheus_1   ... done
Creating promgen_worker_1       ... done

```

