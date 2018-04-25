<a href="https://github.com/benkungawscert1/Prom/wiki"><img src="https://github.com/benkungawscert1/webhook1/blob/master/home.png" align="top" height="18" width="18">Wiki Prom Home</a> &gt;&gt;
<a href="https://github.com/benkungawscert1/Prom/wiki/Promgen-Installation-method---binary">Promgen: Installation Binary Method</a>
&gt;&gt;
<a href="https://github.com/benkungawscert1/Prom/wiki/Section-8--Alertmanager-Installation-method-binary">Section 8 - Alertmanager Installation -- binary method</a>
***

#### [Section 7 - Prometheus Installation -- binary method](https://github.com/benkungawscert1/Prom/wiki/Section-7---Prometheus-Installation-method--binary)
#### <img src="https://github.com/benkungawscert1/webhook1/blob/master/point_images.png" align="top" height="18" width="18">[Section 8 - Alertmanager Installation -- binary method](https://github.com/benkungawscert1/Prom/wiki/Section-8--Alertmanager-Installation-method-binary)
#### [Section 9 - Promgen configuration settings](https://github.com/benkungawscert1/Prom/wiki/Section-9-Promgen-configuration-file-for-Prometheus-and-Alertmanager)
#### [ Section 10 - Prometheus configuration settings ](https://github.com/benkungawscert1/Prom/wiki/Section-10---Prometheus.yml)

# Alertmanager Installation method - binary
``` shell
# cd ~
# wget https://github.com/prometheus/alertmanager/releases/download/v0.15.0-rc.0/alertmanager-0.15.0-rc.0.linux-amd64.tar.gz
# tar -xvzf alertmanager-0.15.0-rc.0.linux-amd64.tar.gz
# cd alertmanager-0.15.0-rc.0.linux-amd64/
# ./alertmanager --config.file="simple.yml" --web.listen-address=":9093"
```

# firewall
``` shell
# firewall-cmd --permanent --add-port=9093/tcp
# firewall-cmd --reload
```

# Login
http://10.16.1.100:9093/#/status

![https://github.com/benkungawscert1/webhook1/blob/master/promgen_027_alertmanager_status.png](https://github.com/benkungawscert1/webhook1/blob/master/promgen_027_alertmanager_status.png)