<a href="https://github.com/benkungawscert1/Prom/wiki"><img src="https://github.com/benkungawscert1/webhook1/blob/master/home.png" align="top" height="18" width="18">Wiki Prom Home</a> &gt;&gt;
<a href="https://github.com/benkungawscert1/Prom/wiki/Promgen-Installation-method---binary">Promgen: Installation Binary Method</a>
&gt;&gt;
<a href="https://github.com/benkungawscert1/Prom/wiki/Section-10---Prometheus.yml">Section 10 - Prometheus configuration settings</a>
***

#### [ Section 10 - Prometheus configuration settings ](https://github.com/benkungawscert1/Prom/wiki/Section-10---Prometheus.yml)
##### <img src="https://github.com/benkungawscert1/webhook1/blob/master/point_images.png" align="top" height="18" width="18"></a>[ Section 10.1 - Prometheus.yml for target](https://github.com/benkungawscert1/Prom/wiki/Section-10.1---Prometheus.yml-target)
##### [ Section 10.2 - Prometheus.yml for rule](https://github.com/benkungawscert1/Prom/wiki/Section-10.2---Prometheus.yml-rule)
##### [ Section 10.3 - Prometheus.yml for alertmanager](https://github.com/benkungawscert1/Prom/wiki/Section-10.3---Prometheus.yml-for-alertmanager)
##### [ Section 10.4 - Prometheus.yml for blackbox](https://github.com/benkungawscert1/Prom/wiki/Section-10.4---Prometheus.yml-for-blackbox)



# Prometheus configuration file
## Using file_sd_configs to address the target file
``` shell
#vi /usr/local/prometheus/prometheus.yml

scrape_configs:
  # The job name is added as a label `job=<job_name>` to any timeseries scraped from this config.

  - job_name: 'promgen'
    file_sd_configs:
      - files:
        - "/usr/local/prometheus/prometheus/rules/promgen.target.json"
```
## Using relabel_configs for adding alertmanager labels
``` shell
scrape_configs:
  # The job name is added as a label `job=<job_name>` to any timeseries scraped from this config.

  - job_name: 'Target'
    file_sd_configs:
      - files:
        - "/usr/local/prometheus/rules/promgen.target.json"
    relabel_configs:
      - source_labels: [__address__]
        regex: ^(.*):\d+$
        target_label: IP
        replacement: $1
      - source_labels: [__address__]
        regex: ^(.*):\d+$
        target_label: Hostname
        replacement: $1

```


# Promgen add a farm
![https://github.com/benkungawscert1/webhook1/blob/master/promgen_027_web_add_farm.png](https://github.com/benkungawscert1/webhook1/blob/master/promgen_027_web_add_farm.png)
# Prometheus targets
http://10.16.1.100:9090/targets
![https://github.com/benkungawscert1/webhook1/blob/master/prometheus_target.png](https://github.com/benkungawscert1/webhook1/blob/master/prometheus_target.png)
# Prometheus service discovery
http://10.16.1.100:9090/service-discovery
![https://github.com/benkungawscert1/webhook1/blob/master/prometheus_service_discovery.png](https://github.com/benkungawscert1/webhook1/blob/master/prometheus_service_discovery.png)