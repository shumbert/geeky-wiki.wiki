# Links
- https://blog.codeship.com/tuning-nginx/
- https://github.com/denji/nginx-tuning
- https://linode.com/docs/web-servers/nginx/nginx-installation-and-basic-setup/
- https://serverfault.com/questions/787919/optimal-value-for-nginx-worker-connections
- https://www.digitalocean.com/community/tutorials/how-to-optimize-nginx-configuration
- https://www.nginx.com/blog/tuning-nginx/
- https://www.nginx.com/resources/wiki/start/topics/tutorials/config_pitfalls/?highlight=pitfalls  

# Benchmarking
Use Apache Benchmark for benchmarking (https://httpd.apache.org/docs/2.4/programs/ab.html). On debian install it with:
```
sudo apt install apache2-utils
```

Then run with:
```
ab -c10000 -n50 https://example.com
```
