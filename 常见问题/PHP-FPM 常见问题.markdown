- 进入PHP容器命令：
```
$ docker container exec -it ecjiadocker_ecjia-php_1 /bin/bash
```
##### 1. 在启动 PHP-FPM，出现以下错误：
```
ERROR: unable to bind listening socket for address '127.0.0.1:30001': Address already in use (98)  
ERROR: FPM initialization failed
```
**解决办法：**
说明有进程占用30001端口，杀掉进程：
```
$ sudo kill -9 $(sudo lsof -i tcp:30001 -t)
```
重启 PHP-FPM：
```
$ docker-compose restart ecjia-php
```
##### 2. 网站无法打开，查看报错日志出现
```
connect() failed (111: Connection refused) while connecting to upstream, client: 192.168.2.109, server: localhost, request: "GET / HTTP/1.1", upstream: "fastcgi://127.0.0.1:9000", host: "192.168.2.110"
```
**解决办法：**  
- 查看 PHP-FPM 是否运行，可通过以下命令查看：
```
netsata -an | grep 9000
```
如未发现 PHP-FPM 进程，启动之。  
- 更多的时候是 PHP 队列满了，需要修改php-fpm.conf配置文件的部分参数，
```
$ vim services/php-fpm/php.ini-版本号
```  
一般情况下把`pm.max_children`数值慢慢调大，然后重启 PHP-FPM 后继续观察。  
重启 PHP-FPM
```
$ docker-compose restart ecjia-php
```
##### 3. 待补充