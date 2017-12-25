* ##### 在启动php-fpm，出现以下错误：
```
ERROR: unable to bind listening socket for address '127.0.0.1:30001': Address already in use (98)  
ERROR: FPM initialization failed
```
**解决办法：**
```
netstat -lntup | grep 30001   
killall php-fpm
```
* ##### 网站无法打开，查看报错日志出现
```
connect() failed (111: Connection refused) while connecting to upstream, client: 192.168.2.109, server: localhost, request: "GET / HTTP/1.1", upstream: "fastcgi://127.0.0.1:9000", host: "192.168.2.110"
```
**解决办法：**  
1. 查看php-fpm是否运行，可通过以下命令查看：
```
netsata -an | grep 9000
```
如未发现php-fpm进程，启动之。  
2. php队列满了，需要修改php-fpm.conf配置文件的部分参数，一般情况下把`pm.max_children`数值慢慢调大，然后重启php-fpm后继续观察。
* ##### 待补充