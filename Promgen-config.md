Promgen config
``` shell
# vi /root/.config/promgen/promgen.yml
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
  url: http://alertmanager:9093

# Settings related to target configuration file.
config_writer:
  # Output target configuration to this path
  path: /usr/local/prometheus/rules/promgen.target.json
```


