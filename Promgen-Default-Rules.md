Prometheus Test Plan

| alert                                             | expr                                           |
| ---                                               | ---                                            |
| PromUnitTest_alertmanagerConfigLastReloadState    | alertmanager_config_last_reload_successful !=1 |
| PromUnitTest_grafanaInstanceStartTotal            | grafana_instance_start_total !=1               |

