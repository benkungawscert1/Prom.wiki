Section 10.2   Prometheus.yml rule
# Prometheus rules
``` shell
# Load rules once and periodically evaluate them according to the global 'evaluation_interval'.
rule_files:
  # - "first_rules.yml"
  # - "second_rules.yml"
  - "/usr/local/prometheus/rules/promgen.rule.yml"
```
# Prometheus rules
http://10.16.1.100:9090/rules