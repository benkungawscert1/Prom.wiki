<a href="https://github.com/benkungawscert1/Prom/wiki"><img src="https://github.com/benkungawscert1/webhook1/blob/master/home.png" align="top" height="18" width="18">Wiki Prom Home</a> &gt;&gt;
<a href="https://github.com/benkungawscert1/Prom/wiki/Promgen-Installation-method---binary">Promgen: Installation Binary Method</a>
***
#### [ [Promgen: Installation Binary Method ](https://github.com/benkungawscert1/Prom/wiki/Promgen-Installation-method---binary)|[Promgen: Self Test](https://github.com/benkungawscert1/Prom/wiki/Promgen-Self-Test) | [Promgen: Test Server Links](https://github.com/benkungawscert1/Prom/wiki/My-Prom-Servers) | [Promgen: Documents](https://github.com/benkungawscert1/Prom/wiki/Reference-Prom-Documents) ]
****


### <img src="https://github.com/benkungawscert1/webhook1/blob/master/section_icon.png" align="top" height="18" width="18"></a>Promegen Installation
#### [Section 1 - System Components Installation](https://github.com/benkungawscert1/Prom/wiki/Section-1---System-Components-Installation)
####  [Section 2 - MySQL Database Configurations](https://github.com/benkungawscert1/Prom/wiki/Section-2---MySQL-Database-Configurations)
####  [Section 3 - Deploying Promgen Application](https://github.com/benkungawscert1/Prom/wiki/Section-3---Deploying-Promgen-Application)
####  [Section 4 - Web Server Deployment](https://github.com/benkungawscert1/Prom/wiki/Section-4---Web-Server-Deployment)
####  [Section 5 - Promgen Worker](https://github.com/benkungawscert1/Prom/wiki/Section-5-Promgen-Worker)
####   [Section 6 - Promgen Login](https://github.com/benkungawscert1/Prom/wiki/Section-6---Promgen-Login)

### <img src="https://github.com/benkungawscert1/webhook1/blob/master/section_icon.png" align="top" height="18" width="18"></a>Configuration of Prometheus and Alertmanager 
#### [Section 7 - Prometheus Installation -- binary method](https://github.com/benkungawscert1/Prom/wiki/Section-7---Prometheus-Installation-method--binary)
#### [Section 8 - Alertmanager Installation -- binary method](https://github.com/benkungawscert1/Prom/wiki/Section-8--Alertmanager-Installation-method-binary)
#### [Section 9 - Promgen configuration settings](https://github.com/benkungawscert1/Prom/wiki/Section-9-Promgen-configuration-file-for-Prometheus-and-Alertmanager)
#### [ Section 10 - Prometheus configuration settings ](https://github.com/benkungawscert1/Prom/wiki/Section-10---Prometheus.yml)


### <img src="https://github.com/benkungawscert1/webhook1/blob/master/section_icon.png" align="top" height="18" width="18"></a>Promgen User Interface  
#### [ Section 11 - Promgen web](https://github.com/benkungawscert1/Prom/wiki/Section-11---Promgen-web)
##### [ Section 11.1 - Promgen alert slience](https://github.com/benkungawscert1/Prom/wiki/Section-11.1---Promgen-web-alert-slience)
#### [ Section 12 - Promgen CLI](https://github.com/benkungawscert1/Prom/wiki/Section-12---Promgen-cli)
#### [ Section 13 - Diango Administration](https://github.com/benkungawscert1/Prom/wiki/Section-13---Diango-Administration)

### <img src="https://github.com/benkungawscert1/webhook1/blob/master/section_icon.png" align="top" height="18" width="18"></a>Exporter
#### [ Section 14 - Exporter](https://github.com/benkungawscert1/Prom/wiki/Section-14---Export)




#### promgen email testing

''' shell
cp -r /root/promgen/promgen/tests/examples  /usr/lib/python3.6/site-packages/promgen-0.27.dev0-py3.6.egg/promgen/tests


curl http://localhost:9090/api/v1/alertmanagers
curl http://10.16.1.100:9093/api/v1/alerts
'''


