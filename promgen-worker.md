promgen worker 
``` shell
# mkdir -p ~/redis ~/redis/data
# cd  ~/redis/data
# docker run --name redis -p 6379:6379 -v $PWD/data:/data  -d redis:3.2 redis-server --appendonly yes


```
