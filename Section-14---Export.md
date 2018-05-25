<a href="https://github.com/benkungawscert1/Prom/wiki/Promgen-Installation-method---binary"><img src="https://github.com/benkungawscert1/webhook1/blob/master/home.png" align="top" height="18" width="18">Promgen</a>

# node-exporter
``` shell
docker run -d --name node_exporter -p 9100:9100 prom/node-exporter
```

# redis_exporter
https://github.com/oliver006/redis_exporter/releases/
``` shell
# wget https://github.com/oliver006/redis_exporter/releases/download/v0.17.2/redis_exporter-v0.17.2.linux-amd64.tar.gz
# tar -xvzf redis_exporter-v0.17.2.linux-amd64.tar.gz
# ./redis_exporter
```
# mysqld_exporter

https://github.com/prometheus/mysqld_exporter/releases/

```shell mysqld-exporter
# cd ~
# wget https://github.com/prometheus/mysqld_exporter/releases/download/v0.10.0/mysqld_exporter-0.10.0.linux-amd64.tar.gz -O mysqld_exporter-0.10.0.linux-amd64.tar.gz

#  tar -xvzf mysqld_exporter-0.10.0.linux-amd64.tar.gz
#  cd mysqld_exporter-0.10.0.linux-amd64/
# ./mysqld_exporter --config.my-cnf="/root/.my.cnf"

```
https://petargitnik.github.io/blog/2018/01/07/how-to-install-mysql-exporter-for-prometheus-2.0-on-ubuntu-16.04

# nginx-vts-exporter
https://github.com/hnlq715/nginx-vts-exporter/releases
``` shell
# wget https://github.com/hnlq715/nginx-vts-exporter/releases/download/v0.10.3/nginx-vts-exporter-0.10.3.linux-amd64.tar.gz
# tar -xvzf nginx-vts-exporter-0.10.3.linux-amd64.tar.gz
# cd nginx-vts-exporter-0.10.3.linux-amd64
```
# blackbox_exporter
https://github.com/prometheus/blackbox_exporter/releases
``` shell
# wget https://github.com/prometheus/blackbox_exporter/releases/download/v0.12.0/blackbox_exporter-0.12.0.linux-amd64.tar.gz
# tar -xvzf blackbox_exporter-0.12.0.linux-amd64.tar.gz
# cd blackbox_exporter-0.12.0.linux-amd64/
# ./blackbox_exporter --config.file="blackbox.yml"
```

# wmi_exporter
https://github.com/martinlindhe/wmi_exporter
``` shell
C:\Users\Administrator\Downloads\wmi_exporter-amd64>
.\wmi_exporter.exe  --collectors.enabled="cpu,cs,logical_disk,net,os,service,system" --collector.service.ser
vices-where "Name='wmi_exporter'"
```

# grafana
``` shell
# mkdir -p /var/lib/grafana
# docker run -d -v /var/lib/grafana  --name grafana-storage busybox:latest
# docker run -d -p 3000:3000  --name=grafana  --volumes-from grafana-storage  grafana/grafana
```

