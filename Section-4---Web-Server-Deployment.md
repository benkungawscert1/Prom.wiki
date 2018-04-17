<a href="https://github.com/benkungawscert1/Prom/wiki/Promgen-Installation-method---binary"><img src="https://github.com/benkungawscert1/webhook1/blob/master/home.png" align="top" height="18" width="18">Promgen</a>
#### [Section 1 - System Components Installation](https://github.com/benkungawscert1/Prom/wiki/Section-1---System-Components-Installation)
####  [Section 2 - MySQL Database Configurations](https://github.com/benkungawscert1/Prom/wiki/Section-2---MySQL-Database-Configurations)
####  [Section 3 - Deploying Promgen Application](https://github.com/benkungawscert1/Prom/wiki/Section-3---Deploying-Promgen-Application)
####  <img src="https://github.com/benkungawscert1/webhook1/blob/master/point_images.png" align="top" height="18" width="18"></a> [Section 4 - Web Server Deployment](https://github.com/benkungawscert1/Prom/wiki/Section-4---Web-Server-Deployment)
####  [Section 5 - Promgen Worker](https://github.com/benkungawscert1/Prom/wiki/Section-5-Promgen-Worker)
####   [Section 6 - Promgen Login](https://github.com/benkungawscert1/Prom/wiki/Section-6---Promgen-Login)
# Section 4 - Web Server Deployment
# nginx 
``` shell
# yum install nginx -y
# systemctl start nginx
# systemctl status nginx
# sudo systemctl enable ngin
# mkdir -p /etc/nginx/sites-available/
# vi /etc/nginx/sites-available/promgen.conf
server {
    listen 80;
    server_name 10.16.1.100;

  access_log /var/log/nginx/promgen.access_log main;
  error_log  /var/log/nginx/promgen.error_log;

      location /static/ {
        alias /pg_static/;
    }

  location / {
    proxy_pass http://10.16.1.100:8000;
    proxy_set_header X-Forwarded-Host $server_name;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-Proto $scheme;
  }
}
# cd /etc/nginx/conf.d/
# sudo ln -s /etc/nginx/sites-available/promgen.conf
# sudo systemctl  restart nginx
```
# promgen static
``` shell
# mkdir -p  /pg_static
# sudo cp -r /root/.cache/promgen/* /pg_static/
# sudo chown -R nginx /pg_static/*
# sudo chmod 755 /pg_static/*

```

# gunicorn package
``` shell
# pip3 install gunicorn
Collecting gunicorn
  Downloading gunicorn-19.7.1-py2.py3-none-any.whl (111kB)
    100% |████████████████████████████████| 112kB 720kB/s
Installing collected packages: gunicorn
Successfully installed gunicorn-19.7.1
# mkdir -p /promgen
# vi /promgen/gunicorn_config.py
command = '/usr/bin/gunicorn'
bind = '10.16.1.100:8000'
workers = 3
```

# supervisord
``` shell 
# sudo yum install supervisor -y
# sudo systemctl start supervisord
# sudo systemctl enable supervisord
# vi /etc/supervisord.conf
[program:promgen]
command = gunicorn -c /promgen/gunicorn_config.py "promgen.wsgi:application" 
```
# Restart the required services 
``` shell
# sudo systemctl restart supervisord
# sudo systemctl restart nginx
```
# firewall allow
``` shell
# sudo systemctl restart nginx
# sudo setenforce 0
# getenforce
Permissive
# firewall-cmd --permanent --add-port=80/tcp
success
# firewall-cmd --reload
success
```


