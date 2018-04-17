<a href="https://github.com/benkungawscert1/Prom/wiki/Promgen-Installation-method---binary"><img src="https://github.com/benkungawscert1/webhook1/blob/master/home.png" align="top" height="18" width="18">Promgen</a>

#### [Section 9 - Promgen configuration file for Prometheus and Alertmanager](https://github.com/benkungawscert1/Prom/wiki/Section-9-Promgen-configuration-file-for-Prometheus-and-Alertmanager)
##### <img src="https://github.com/benkungawscert1/webhook1/blob/master/point_images.png" align="top" height="18" width="18"></a>[ Section 9.0 - Promgen.yml configuration](https://github.com/benkungawscert1/Prom/wiki/Section-9.0-Promgen.yml-configuration)
##### [Section 9.1 - Prometheus target file](https://github.com/benkungawscert1/Prom/wiki/Section-9.1-Prometheus-target-file)
##### [ Section 9.2 - Prometheus rule file](https://github.com/benkungawscert1/Prom/wiki/Section-9.2-Prometheus-Rule-files)


# Promgen configuration file (partial)
``` shell
# Prometheus settings
# These are used for Promgen to automatically trigger a reload on target changes
prometheus:
  url: http://10.16.1.100:9090/
  version: 2
  # Path to promtool to verify valid rules file
  promtool: /usr/local/prometheus/promtool
  # Output rule configuration to this path
  rules: /usr/local/prometheus/rules/promgen.rule.yml

alertmanager:
  url: http://10.16.1.100:9093
# Settings related to target configuration file.
config_writer:
  # Output target configuration to this path
  path: /usr/local/prometheus/rules/promgen.target.json
```