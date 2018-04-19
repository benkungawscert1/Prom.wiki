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
docker run -d -p 9104:9104  --name mysqld-exporter -e DATA_SOURCE_NAME="USERNAME:PASSWORD@(localhost:3306)/DATABASE_TABLENAME" prom/mysqld-exporter
```


# grafana
``` shell
# mkdir -p /var/lib/grafana
# docker run -d -v /var/lib/grafana  --name grafana-storage busybox:latest
# docker run -d -p 3000:3000  --name=grafana  --volumes-from grafana-storage  grafana/grafana
```

