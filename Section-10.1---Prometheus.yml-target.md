# Prometheus configuration file
``` shell
#vi /usr/local/prometheus/prometheus.yml

scrape_configs:
  # The job name is added as a label `job=<job_name>` to any timeseries scraped from this config.

  - job_name: 'promgen'
    file_sd_configs:
      - files:
        - "/usr/local/prometheus/prometheus/rules/promgen.target.json"
```
# Promgen add a farm

# Prometheus targets
http://10.16.1.100:9090/targets

# Prometheus service discovery
http://10.16.1.100:9090/service-discovery