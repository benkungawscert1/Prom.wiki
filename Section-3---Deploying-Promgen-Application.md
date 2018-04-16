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
System check identified some issues:

WARNINGS:
?: (mysql.W002) MySQL Strict Mode is not set for database connection 'default'
        HINT: MySQL's Strict Mode fixes many data integrity problems in MySQL, such as data truncation upon insertion, by escalating warnings into errors. It is strongly recommended you activate it. See: https://docs.djangoproject.com/en/1.11/ref/databases/#mysql-sql-mode
Operations to perform:
  Apply all migrations: admin, auth, contenttypes, promgen, sessions, sites, social_django
Running migrations:
  Applying contenttypes.0001_initial... OK
  Applying auth.0001_initial... OK
  Applying admin.0001_initial... OK
  Applying admin.0002_logentry_remove_auto_add... OK
  Applying contenttypes.0002_remove_content_type_name... OK
  Applying auth.0002_alter_permission_name_max_length... OK
  Applying auth.0003_alter_user_email_max_length... OK
  Applying auth.0004_alter_user_username_opts... OK
  Applying auth.0005_alter_user_last_login_null... OK
  Applying auth.0006_require_contenttypes_0002... OK
  Applying auth.0007_alter_validators_add_error_messages... OK
  Applying auth.0008_alter_user_username_max_length... OK
  Applying sites.0001_initial... OK
  Applying sites.0002_alter_domain_unique... OK
  Applying promgen.0001_squashed_0044_common-rules... OK
  Applying sessions.0001_initial... OK
  Applying social_django.0001_initial... OK
  Applying social_django.0002_add_related_name... OK
  Applying social_django.0003_alter_email_max_length... OK
  Applying social_django.0004_auto_20160423_0400... OK
  Applying social_django.0005_auto_20160727_2333... OK
  Applying social_django.0006_partial... OK
  Applying social_django.0007_code_timestamp... OK
  Applying social_django.0008_partial_timestamp... OK
  Adding default admin user
BE SURE TO UPDATE THE PASSWORD!!!
  Adding default shard


```
