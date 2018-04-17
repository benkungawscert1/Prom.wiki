Section 10.2   Prometheus.yml rule

``` shell
# Load rules once and periodically evaluate them according to the global 'evaluation_interval'.
rule_files:
  # - "first_rules.yml"
  # - "second_rules.yml"
  - "/usr/local/prometheus/rules/promgen__rules.yml"
```