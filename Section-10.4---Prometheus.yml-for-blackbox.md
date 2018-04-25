<a href="https://github.com/benkungawscert1/Prom/wiki"><img src="https://github.com/benkungawscert1/webhook1/blob/master/home.png" align="top" height="18" width="18">Wiki Prom Home</a> &gt;&gt;
<a href="https://github.com/benkungawscert1/Prom/wiki/Promgen-Installation-method---binary">Promgen: Installation Binary Method</a>
&gt;&gt;
<a href="https://github.com/benkungawscert1/Prom/wiki/Section-10---Prometheus.yml">Section 10 - Prometheus configuration settings</a>
***
#### [ Section 10 - Prometheus configuration settings ](https://github.com/benkungawscert1/Prom/wiki/Section-10---Prometheus.yml)
##### [ Section 10.1 - Prometheus.yml for target](https://github.com/benkungawscert1/Prom/wiki/Section-10.1---Prometheus.yml-target)
##### [ Section 10.2 - Prometheus.yml for rule](https://github.com/benkungawscert1/Prom/wiki/Section-10.2---Prometheus.yml-rule)
##### [ Section 10.3 - Prometheus.yml for alertmanager](https://github.com/benkungawscert1/Prom/wiki/Section-10.3---Prometheus.yml-for-alertmanager)

##### <img src="https://github.com/benkungawscert1/webhook1/blob/master/point_images.png" align="top" height="18" width="18"></a>[ Section 10.4 - Prometheus.yml for blackbox](https://github.com/benkungawscert1/Prom/wiki/Section-10.4---Prometheus.yml-for-blackbox)

# Prometheus configuration file
## Using file_sd_configs to address the blackbox file
``` shell
#vi /usr/local/prometheus/prometheus.yml
  - job_name: 'Blackbox'
    scheme: http
    metrics_path: /probe
    params:
     module: [http_2xx]
    file_sd_configs:
     - files:
       - "/usr/local/prometheus/rules/promgen.blackbox.json"
```
