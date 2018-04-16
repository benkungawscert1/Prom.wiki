promgen worker 
``` shell
# mkdir -p ~/redis ~/redis/data
# cd  ~/redis/data
# docker run --name redis -p 6379:6379 -v $PWD/data:/data  -d redis:3.2 redis-server --appendonly yes
# docker ps
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS                    NAMES
b4ff71108806        redis:3.2           "docker-entrypoint.s…"   44 seconds ago      Up 41 seconds       0.0.0.0:6379->6379/tcp   redis



```
