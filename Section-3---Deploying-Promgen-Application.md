<a href="https://github.com/benkungawscert1/Prom/wiki/Promgen-Installation-method---binary"><img src="https://github.com/benkungawscert1/webhook1/blob/master/home.png" align="top" height="18" width="18">Promgen</a>

#### [Section 1 - System Components Installation](https://github.com/benkungawscert1/Prom/wiki/Section-1---System-Components-Installation)
####  [Section 2 - MySQL Database Configurations](https://github.com/benkungawscert1/Prom/wiki/Section-2---MySQL-Database-Configurations)
####  <img src="https://github.com/benkungawscert1/webhook1/blob/master/point_images.png" align="top" height="18" width="18"></a> [Section 3 - Deploying Promgen Application](https://github.com/benkungawscert1/Prom/wiki/Section-3---Deploying-Promgen-Application)
####  [Section 4 - Web Server Deployment](https://github.com/benkungawscert1/Prom/wiki/Section-4---Web-Server-Deployment)
####  [Section 5 - Promgen Worker](https://github.com/benkungawscert1/Prom/wiki/Section-5-Promgen-Worker)
####   [Section 6 - Promgen Login](https://github.com/benkungawscert1/Prom/wiki/Section-6---Promgen-Login)
# Section 3 - Deploying Promgen Application
``` shell
# pip3 install mysqlclient
Collecting mysqlclient
  Using cached mysqlclient-1.3.12.tar.gz
Installing collected packages: mysqlclient
  Running setup.py install for mysqlclient ... done
Successfully installed mysqlclient-1.3.12

# cd ~
# git clone https://github.com/line/promgen.git
# sudo mkdir -p ~/.config/promgen
# sudo chmod 777 ~/.config/promgen
# cd ~/.config/promgen
```
* Create a file  CELERY_BROKER_URL 
``` shell
# touch CELERY_BROKER_URL
# chmod 777 CELERY_BROKER_URL
# echo 'redis://localhost:6379/0' >CELERY_BROKER_URL
# touch CELERY_BROKER_URL
```
* Create a file DATABASE_URL
``` shell 
# touch DATABASE_URL
# chmod 777 DATABASE_URL
# echo 'mysql://root:12345678@localhost:3306/promgen' > DATABASE_URL

```
* Create a file promgen.yml
``` shell 
cp /root/promgen/promgen/tests/examples/promgen.yml .
```

* firewall
``` shell
# firewall-cmd --permanent --add-port=3306/tcp
# firewall-cmd --reload
```


* Run Promgen Web
``` shell
# cd ~/promgen/
# python3 setup.py install
Finished processing dependencies for promgen==0.27.dev0

# promgen bootstrap
# promgen migrate
# promgen createsuperuser
# promgen collectstatic
84 static files copied to '/root/.cache/promgen'.
# promgen runserver 0.0.0.0:8000
Performing system checks...

System check identified no issues (0 silenced).
April 16, 2018 - 23:02:35
Django version 1.11.12, using settings 'promgen.settings'
Starting development server at http://0.0.0.0:8000/
Quit the server with CONTROL-C.

```

