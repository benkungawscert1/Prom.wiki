<a href="https://github.com/benkungawscert1/Prom/wiki/Promgen-Installation-method2(ongoing)"><img src="https://github.com/benkungawscert1/webhook1/blob/master/home.png" align="top" height="18" width="18">

#### [Section 2 - MySQL Database Configurations](https://github.com/benkungawscert1/Prom/wiki/Section-2---MySQL-Database-Configurations)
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
# echo 'mysql://root:12345678@127.0.0.1/promgen' > DATABASE_URL

```
* Create a file promgen.yml
``` shell 
cp /root/promgen/promgen/tests/examples/promgen.yml .
```

* Run Promgen Web
``` shell
# cd ~/promgen/
# python3 setup.py install
Finished processing dependencies for promgen==0.27.dev0

# promgen bootstrap
/usr/lib/python3.6/site-packages/promgen-0.27.dev0-py3.6.egg/promgen/settings.py:220: UserWarning: Unset SECRET_KEY setting to random for now
  warnings.warn('Unset SECRET_KEY setting to random for now')
Bootstrapping Promgen
Use )!5iq633ay(%$-1l#)h8b89^koqhfn4l@qjzgb5zgr%3)9cti# for SECRET_KEY ? (yes/no) yes
Writing )!5iq633ay(%$-1l#)h8b89^koqhfn4l@qjzgb5zgr%3)9cti# to /root/.config/promgen/SECRET_KEY
  Setting DATABASE_URL exists
  Setting CELERY_BROKER_URL exists

# promgen migrate

```
