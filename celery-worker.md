
``` shell
[root@promgen14 redis]# celery -A promgen worker -l info --queue 10.16.1.101,celery
/usr/lib/python3.6/site-packages/celery-4.1.0-py3.6.egg/celery/platforms.py:795: RuntimeWarning: You're running the worker with superuser privileges: this is
absolutely not recommended!

Please specify a different user using the -u option.

User information: uid=0 euid=0 gid=0 egid=0

  uid=uid, euid=euid, gid=gid, egid=egid,

 -------------- celery@promgen14 v4.1.0 (latentcall)
---- **** -----
--- * ***  * -- Linux-3.10.0-693.el7.x86_64-x86_64-with-centos-7.4.1708-Core 2018-04-13 08:50:42
-- * - **** ---
- ** ---------- [config]
- ** ---------- .> app:         promgen:0x7f5b28704940
- ** ---------- .> transport:   redis://localhost:6379/0
- ** ---------- .> results:     disabled://
- *** --- * --- .> concurrency: 1 (prefork)
-- ******* ---- .> task events: OFF (enable -E to monitor tasks in this worker)
--- ***** -----
 -------------- [queues]
                .> 10.16.1.101      exchange=10.16.1.101(direct) key=10.16.1.101
                .> celery           exchange=celery(direct) key=celery
                .> promgen14        exchange=(direct) key=promgen14

[tasks]
  . promgen.celery.debug_task
  . promgen.prometheus.reload_prometheus
  . promgen.prometheus.write_config
  . promgen.prometheus.write_rules
  . promgen.prometheus.write_urls
  . promgen.tasks.send_notification

[2018-04-13 08:50:42,318: INFO/MainProcess] Connected to redis://localhost:6379/0
[2018-04-13 08:50:42,355: INFO/MainProcess] mingle: searching for neighbors
[2018-04-13 08:50:43,382: INFO/MainProcess] mingle: all alone
[2018-04-13 08:50:43,435: INFO/MainProcess] celery@promgen14 ready.
[2018-04-13 08:50:43,582: INFO/MainProcess] Received task: promgen.celery.debug_task[e767cc37-2ad6-49ef-849b-7e411574cbf7]
[2018-04-13 08:50:43,590: WARNING/ForkPoolWorker-1] Request: <Context: {'lang': 'py', 'task': 'promgen.celery.debug_task', 'id': 'e767cc37-2ad6-49ef-849b-7e411574cbf7', 'eta': None, 'expires': None, 'group': None, 'retries': 0, 'timelimit': [None, None], 'root_id': 'e767cc37-2ad6-49ef-849b-7e411574cbf7', 'parent_id': None, 'argsrepr': '()', 'kwargsrepr': '{}', 'origin': 'gen43081@promgen14', 'reply_to': 'c4813630-5339-3209-bddf-9592238bd6cf', 'correlation_id': 'e767cc37-2ad6-49ef-849b-7e411574cbf7', 'delivery_info': {'exchange': '', 'routing_key': 'promgen14', 'priority': 0, 'redelivered': None}, 'args': [], 'kwargs': {}, 'hostname': 'celery@promgen14', 'is_eager': False, 'callbacks': None, 'errbacks': None, 'chain': None, 'chord': None, 'called_directly': False, '_protected': 1}>
[2018-04-13 08:50:43,591: INFO/ForkPoolWorker-1] Task promgen.celery.debug_task[e767cc37-2ad6-49ef-849b-7e411574cbf7] succeeded in 0.0020986420022381935s: None
[2018-04-13 08:51:36,746: INFO/MainProcess] Received task: promgen.prometheus.write_config[a97f8303-2d5f-4c91-a6de-f52dbc6b0c39]
[2018-04-13 08:51:37,035: INFO/ForkPoolWorker-1] Task promgen.prometheus.write_config[a97f8303-2d5f-4c91-a6de-f52dbc6b0c39] succeeded in 0.28492743400056497s: None
[2018-04-13 08:52:12,077: INFO/MainProcess] Received task: promgen.prometheus.write_config[56f4543a-ba8a-490e-9f19-2fea15f4323a]
[2018-04-13 08:52:12,502: INFO/ForkPoolWorker-1] Task promgen.prometheus.write_config[56f4543a-ba8a-490e-9f19-2fea15f4323a] succeeded in 0.42306712399658863s: None

```