<a href="https://github.com/benkungawscert1/Prom/wiki"><img src="https://github.com/benkungawscert1/webhook1/blob/master/home.png" align="top" height="18" width="18">Wiki Prom Home</a> &gt;&gt;
<a href="https://github.com/benkungawscert1/Prom/wiki/Promgen-Installation-method---binary">Promgen: Installation Binary Method</a>
&gt;&gt;
<a href="https://github.com/benkungawscert1/Prom/wiki/Section-10---Prometheus.yml">Section 10 - Prometheus configuration settings</a>
***
#### [ Section 10 - Prometheus configuration settings ](https://github.com/benkungawscert1/Prom/wiki/Section-10---Prometheus.yml)
##### [ Section 10.1 - Prometheus.yml for target](https://github.com/benkungawscert1/Prom/wiki/Section-10.1---Prometheus.yml-target)
##### <img src="https://github.com/benkungawscert1/webhook1/blob/master/point_images.png" align="top" height="18" width="18"></a>[ Section 10.2 - Prometheus.yml for rule](https://github.com/benkungawscert1/Prom/wiki/Section-10.2---Prometheus.yml-rule)
##### [ Section 10.3 - Prometheus.yml for alertmanager](https://github.com/benkungawscert1/Prom/wiki/Section-10.3---Prometheus.yml-for-alertmanager)
##### [ Section 10.4 - Prometheus.yml for blackbox](https://github.com/benkungawscert1/Prom/wiki/Section-10.4---Prometheus.yml-for-blackbox)

# Prometheus configuration file
``` shell
# Load rules once and periodically evaluate them according to the global 'evaluation_interval'.
rule_files:
  # - "first_rules.yml"
  # - "second_rules.yml"
  - "/usr/local/prometheus/rules/promgen.rule.yml"
```
# Promgen add a rule
![https://github.com/benkungawscert1/webhook1/blob/master/promgen_027_web_edc-1_serviceY_rule_yml.png](https://github.com/benkungawscert1/webhook1/blob/master/promgen_027_web_edc-1_serviceY_rule_yml.png)
# Prometheus rules
http://10.16.1.100:9090/rules

![https://github.com/benkungawscert1/webhook1/blob/master/prometheus_rules.png](https://github.com/benkungawscert1/webhook1/blob/master/prometheus_rules.png)

# Prometheus alerts
http://10.16.1.100:9090/alerts
![https://github.com/benkungawscert1/webhook1/blob/master/prometheus_alerts.png](https://github.com/benkungawscert1/webhook1/blob/master/prometheus_alerts.png)
