<a href="https://github.com/benkungawscert1/Prom/wiki"><img src="https://github.com/benkungawscert1/webhook1/blob/master/home.png" align="top" height="18" width="18">Wiki Prom Home</a> &gt;&gt;
<a href="https://github.com/benkungawscert1/Prom/wiki/Promgen-Installation-method---binary">Promgen: Installation Binary Method</a>
&gt;&gt;
<a href="https://github.com/benkungawscert1/Prom/wiki/Section-10---Prometheus.yml">Section 10 - Prometheus configuration settings</a>
***
#### [ Section 10 - Prometheus configuration settings ](https://github.com/benkungawscert1/Prom/wiki/Section-10---Prometheus.yml)
##### [ Section 10.1 - Prometheus.yml for target](https://github.com/benkungawscert1/Prom/wiki/Section-10.1---Prometheus.yml-target)
##### [ Section 10.2 - Prometheus.yml for rule](https://github.com/benkungawscert1/Prom/wiki/Section-10.2---Prometheus.yml-rule)
##### <img src="https://github.com/benkungawscert1/webhook1/blob/master/point_images.png" align="top" height="18" width="18"></a> [ Section 10.3 - Prometheus.yml for alertmanager](https://github.com/benkungawscert1/Prom/wiki/Section-10.3---Prometheus.yml-alertmanager)
##### [ Section 10.4 - Prometheus.yml for blackbox](https://github.com/benkungawscert1/Prom/wiki/Section-10.4---Prometheus.yml-for-blackbox)

# Prometheus configuration file
``` shell
# Alertmanager configuration
alerting:
  alertmanagers:
  - static_configs:
    - targets:
       - 10.16.1.100:9093

```
# Prometheus alerts (Firing)
http://10.16.1.100:9090/alerts
![https://github.com/benkungawscert1/webhook1/blob/master/prometheus_alerts_active.png](https://github.com/benkungawscert1/webhook1/blob/master/prometheus_alerts_active.png)

# Alertmanager alerts 
http://10.16.1.100:9093/#/alerts

![https://github.com/benkungawscert1/webhook1/blob/master/alertmanager_alerts_active.png](https://github.com/benkungawscert1/webhook1/blob/master/alertmanager_alerts_active.png)

# Promgen receives alerts
![https://github.com/benkungawscert1/webhook1/blob/master/promgen_027_web_alert_active.png](https://github.com/benkungawscert1/webhook1/blob/master/promgen_027_web_alert_active.png)
