docker run -d --name node_exporter -p 9100:9100 prom/node-exporter<br>
docker run -d --name redis_exporter -p 9121:9121 oliver006/redis_exporter