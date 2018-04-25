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

Using relabel_configs for adding alertmanager labels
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
    relabel_configs:
      - source_labels: [__address__]
        regex: (.*)(:80)?
        target_label: __param_target
        replacement: ${1}
      - source_labels: [__param_target]
        regex: (.*)
        target_label: instance
        replacement: ${1}
      - source_labels: []
        regex: .*
        target_label: __address__
        replacement: localhost:9115  # Blackbox exporter.
      #LAB-IP MATCH ADDR:PORT
      - source_labels: [__param_target]
        regex: http://(.*):\d+$
        target_label: IP
        replacement: $1
      - source_labels: [__param_target]
        regex: https://(.*):\d+$
        target_label: IP
        replacement: $1
      #LAB-Hostname MATCH ADDR:PORT
      - source_labels: [__param_target]
        regex: http://(.*):\d+$
        target_label: Hostname
        replacement: $1
      - source_labels: [__param_target]
        regex: https://(.*):\d+$
        target_label: Hostname
        replacement: $1

       #LAB-IP MATCH ADDR/STRING
      - source_labels: [__param_target]
        #regex: http://(.*)/
        regex: http://(.*)/[a-zA-Z]+\W.*$
        target_label: IP
        replacement: $1

      - source_labels: [__param_target]
        #regex: http://(.*)/
        regex: https://(.*)/[a-zA-Z]+\W.*$
        target_label: IP
        replacement: $1

       #LAB-Hostname MATCH ADDR/STRING
      - source_labels: [__param_target]
        #regex: http://(.*)/
        regex: http://(.*)/[a-zA-Z]+\W.*$
        target_label: Hostname
        replacement: $1

      - source_labels: [__param_target]
        #regex: http://(.*)/
        regex: https://(.*)/[a-zA-Z]+\W.*$
        target_label: Hostname
        replacement: $1

```
# Alertmanager labels(IP and Hostname)
![https://github.com/benkungawscert1/webhook1/blob/master/prometheus_blackbox_relabel.png](https://github.com/benkungawscert1/webhook1/blob/master/prometheus_blackbox_relabel.png)