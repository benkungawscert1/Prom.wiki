# Prometheus Installation method - binary
``` shell
# cd ~
# wget https://github.com/prometheus/prometheus/releases/download/v2.1.0/prometheus-2.1.0.linux-amd64.tar.gz
# tar -xvzf prometheus-2.1.0.linux-amd64.tar.gz 
# mv prometheus-2.1.0.linux-amd64 /usr/local/prometheus
# /usr/local/prometheus/prometheus  --config.file="/usr/local/prometheus/prometheus.yml"   --web.console.templates="/usr/local/prometheus/consoles"   --web.console.libraries="/usr/local/prometheus/console_libraries"  --storage.tsdb.path="/var/lib/prometheus"  --web.enable-lifecycle

```
# firewall
``` shell
# firewall-cmd --permanent --add-port=9090/tcp
# firewall-cmd --reload
```

# firewall
``` shell
# systemctl start ntpd
# systemctl enable ntpd
```


# Login 
http://10.16.1.100:9090/graph

