<a href="https://github.com/benkungawscert1/Prom/wiki/Promgen-Installation-method---binary"><img src="https://github.com/benkungawscert1/webhook1/blob/master/home.png" align="top" height="18" width="18">Promgen</a>

#### [  [Section 4 - Web Server Deployment](https://github.com/benkungawscert1/Prom/wiki/Section-4---Web-Server-Deployment)| Next --> [Promgen Login](https://github.com/benkungawscert1/Prom/wiki/Promgen-Login) ]

# Docker Installation 

``` shell
# wget -qO- https://get.docker.com/ | sh
# sudo usermod -aG docker $(whoami
# sudo systemctl enable docker.service
# sudo systemctl start docker.service
# systemctl status docker.service
# docker --version
Docker version 18.04.0-ce, build 3d479c0
```
# redis
``` shell
# mkdir -p ~/redis ~/redis/data
# cd  ~/redis/data
# docker run --name redis -p 6379:6379 -v $PWD/data:/data  -d redis:3.2 redis-server --appendonly yes
# docker ps
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS                    NAMES
b4ff71108806        redis:3.2           "docker-entrypoint.s…"   44 seconds ago      Up 41 seconds       0.0.0.0:6379->6379/tcp   redis

# firewall-cmd --permanent --add-port=6379/tcp
# firewall-cmd --reload
```

# celery worker 

``` shell
[root@promgen19 data]# celery -A promgen worker -l info --queue 10.16.1.100,celery
``` 

# celery worker response
/usr/lib/python3.6/site-packages/celery-4.1.0-py3.6.egg/celery/platforms.py:795: RuntimeWarning: You're running the worker with superuser privileges: this is
absolutely not recommended!

Please specify a different user using the -u option.

User information: uid=0 euid=0 gid=0 egid=0

  uid=uid, euid=euid, gid=gid, egid=egid,

 -------------- celery@promgen19 v4.1.0 (latentcall)
---- **** -----
--- * ***  * -- Linux-3.10.0-693.el7.x86_64-x86_64-with-centos-7.4.1708-Core 2018-04-16 08:42:23
-- * - **** ---
- ** ---------- [config]
- ** ---------- .> app:         promgen:0x7fa513c5cb38
- ** ---------- .> transport:   redis://localhost:6379/0
- ** ---------- .> results:     disabled://
- *** --- * --- .> concurrency: 1 (prefork)
-- ******* ---- .> task events: OFF (enable -E to monitor tasks in this worker)
--- ***** -----
 -------------- [queues]
                .> 10.16.1.100      exchange=10.16.1.100(direct) key=10.16.1.100
                .> celery           exchange=celery(direct) key=celery
                .> promgen19        exchange=(direct) key=promgen19

[tasks]
  . promgen.celery.debug_task
  . promgen.prometheus.reload_prometheus
  . promgen.prometheus.write_config
  . promgen.prometheus.write_rules
  . promgen.prometheus.write_urls
  . promgen.tasks.send_notification

[2018-04-16 08:42:23,565: INFO/MainProcess] Connected to redis://localhost:6379/0
[2018-04-16 08:42:23,590: INFO/MainProcess] mingle: searching for neighbors
[2018-04-16 08:42:24,614: INFO/MainProcess] mingle: all alone
[2018-04-16 08:42:24,668: INFO/MainProcess] celery@promgen19 ready.
[2018-04-16 08:42:24,676: INFO/MainProcess] Received task: promgen.celery.debug_task[0adc8968-be7a-4068-9483-e76e97960bcd]
[2018-04-16 08:42:24,682: WARNING/ForkPoolWorker-1] Request: <Context: {'lang': 'py', 'task': 'promgen.celery.debug_task', 'id': '0adc8968-be7a-4068-9483-e76e97960bcd', 'eta': None, 'expires': None, 'group': None, 'retries': 0, 'timelimit': [None, None], 'root_id': '0adc8968-be7a-4068-9483-e76e97960bcd', 'parent_id': None, 'argsrepr': '()', 'kwargsrepr': '{}', 'origin': 'gen10459@promgen19', 'reply_to': '3a698821-b54f-3160-8ed8-a63baed00892', 'correlation_id': '0adc8968-be7a-4068-9483-e76e97960bcd', 'delivery_info': {'exchange': '', 'routing_key': 'promgen19', 'priority': 0, 'redelivered': None}, 'args': [], 'kwargs': {}, 'hostname': 'celery@promgen19', 'is_eager': False, 'callbacks': None, 'errbacks': None, 'chain': None, 'chord': None, 'called_directly': False, '_protected': 1}>
[2018-04-16 08:42:24,684: INFO/ForkPoolWorker-1] Task promgen.celery.debug_task[0adc8968-be7a-4068-9483-e76e97960bcd] succeeded in 0.0028977270012546796s: None

``` 