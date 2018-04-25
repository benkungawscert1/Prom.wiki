<a href="https://github.com/benkungawscert1/Prom/wiki"><img src="https://github.com/benkungawscert1/webhook1/blob/master/home.png" align="top" height="18" width="18">Wiki Prom Home</a> &gt;&gt;
<a href="https://github.com/benkungawscert1/Prom/wiki/Promgen-Installation-method---binary">Promgen: Installation Binary Method</a>
&gt;&gt;
<a href="https://github.com/benkungawscert1/Prom/wiki/Section-7---Prometheus-Installation-method--binary">Section 7 - Prometheus Installation -- binary method</a>
***


#### <img src="https://github.com/benkungawscert1/webhook1/blob/master/point_images.png" align="top" height="18" width="18"></a>[Section 7 - Prometheus Installation -- binary method](https://github.com/benkungawscert1/Prom/wiki/Section-7---Prometheus-Installation-method--binary)
#### [Section 8 - Alertmanager Installation -- binary method](https://github.com/benkungawscert1/Prom/wiki/Section-8--Alertmanager-Installation-method-binary)
#### [Section 9 - Promgen configuration settings](https://github.com/benkungawscert1/Prom/wiki/Section-9-Promgen-configuration-file-for-Prometheus-and-Alertmanager)
#### [ Section 10 - Prometheus configuration settings ](https://github.com/benkungawscert1/Prom/wiki/Section-10---Prometheus.yml)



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

# ntp
``` shell
# systemctl start ntpd
# systemctl enable ntpd
```


# Login 
http://10.16.1.100:9090/graph

