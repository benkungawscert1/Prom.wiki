<a href="https://github.com/benkungawscert1/Prom/wiki/Promgen-Self-Test"><img src="https://github.com/benkungawscert1/webhook1/blob/master/home.png" align="top" height="18" width="18">Promgen Rules</a>

#### <img src="https://github.com/benkungawscert1/webhook1/blob/master/point_images.png" align="top" height="18" width="18"></a>[Promgen Default Rules](https://github.com/benkungawscert1/Prom/wiki/Promgen-Default-Rules)
#### [Promgen Status View --Grafana](https://github.com/benkungawscert1/Prom/wiki/Promgen-Status-in--Grafana)


<table>
  <tr><th align="left" colspan="2">EDC-1 » EDC-1_svc-1 » P_1_1_Alertmanager</th></tr><tr><th>alert</th> <th>expr</th></tr>
  <tr><td >PromUnitTest_alertmanagerConfigLastReloadState</td> <td>alertmanager_config_last_reload_successful !=1</td>  
  
  <tr><th align="left" colspan="2">EDC-1 » EDC-1_svc-1 » P_1_1_Grafana</th></tr><tr><th>alert</th> <th>expr</th></tr>
  <tr><td>PromUnitTest_grafanaInstanceStartTotal</td> <td>rafana_instance_start_total !=1 </td></tr>
  
  <tr><th align="left" colspan="2">EDC-1 » EDC-1_svc-1 » P_1_1_Node</th></tr><tr><th>alert</th> <th>expr</th></tr>
  <tr><td>PromUintTest_nodeCpuUsageRate</td> <td>100- irate(node_cpu{mode="idle"}[5m])*100 >75</td></tr>
  <tr><td>PromUintTest_nodeMemoryUsageRate</td> <td>(((node_memory_MemTotal  - node_memory_MemFree - node_memory_Cached) / (node_memory_MemTotal)</td></tr>
  <tr><td>PromUnitTest_nodeFileSystemRootfsUsageRate</td> <td>((node_filesystem_size{fstype="rootfs",mountpoint="/"} - node_filesystem_free{fstype="rootfs",mountpoint="/"})/node_filesystem_size{fstype="rootfs",mountpoint="/"} * 100) >75</td></tr>
  <tr><td>PromUnitTest_nodeUpState</td> <td>up != 1 </td></tr>

</table>


## EDC-1 » EDC-1_svc-1 » P_1_1_Node
| alert                                             | expr                                           |
| :---                                              | :---                                           |
| PromUintTest_nodeCpuUsageRate                     | 100- irate(node_cpu{mode="idle"}[5m])*100 >75  |
| PromUintTest_nodeMemoryUsageRate                  |(((node_memory_MemTotal  - node_memory_MemFree - node_memory_Cached) / (node_memory_MemTotal)|
| PromUnitTest_nodeFileSystemRootfsUsageRate        |((node_filesystem_size{fstype="rootfs",mountpoint="/"} - node_filesystem_free{fstype="rootfs",mountpoint="/"})/node_filesystem_size{fstype="rootfs",mountpoint="/"} * 100) >75 |
| PromUnitTest_nodeUpState                          | up != 1                                         |

## EDC-1 » EDC-1_svc-1 » P_1_1_Prometheus
| alert                                             | expr                                            |
| :---                                              | :---                                            |
| PromUintTest_prometheusConfigLastReloadState      | prometheus_config_last_reload_successful !=1    |

## EDC-1 » EDC-1_svc-1 » P_1_1_Sql
| alert                                             | expr                                            |
| :---                                              | :---                                            |
| PromUintTest_mysqlUpState      | mysql_up !=1    |

## EDC-1 » EDC-1_svc-1 » P_1_1_Redis
| alert                                             | expr                                            |
| :---                                              | :---                                            |
| PromUnitTest_redisUpState                         | redis_up !=1                                    |



