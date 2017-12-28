- 进入Nginx容器命令：
```
$ docker container exec -it ecjiadocker_ecjia-web_1 /bin/bash
```
##### 1. 启动程序时候出现：
```
bind() to 0.0.0.0:80 failed (10013: An attempt was made to access a socket in a way forbidden by its access permissions)
```
**解决办法：**
说明有程序在占用80端口，把占用端口的程序干掉：
```
$ sudo kill -9 $(sudo lsof -i tcp:80 -t)
```
重启程序
```
$ docker-compose restart ecjia-web
```
##### 2. 网站时不时无法访问，在nginx log文件时出现：
```
could not build the server_names_hash, you should increase server_names_hash_bucket_size: 32
```
**解决办法：**
编辑　Nginx　配置文件：
```
$ vim services/nginx/nginx.conf
```
在配置文件的`http{ }`段增加一行配置
```
server_names_hash_bucket_size 64;
```
如果64还不够，那么就按32的倍数往上加。
##### 3. 无法启动nginx，启动时报错:
```
nginx: [emerg] unknown directive ";" in /etc/nginx/nginx.conf:55
nginx: configuration file /etc/nginx/nginx.conf test failed
```
**解决办法：**  
这样的报错多为配置文件中有异常文字和异常符号，可以根据提示查找,  
比如上图提示为 /etc/nginx/nginx.conf 文件的第`55`行存在代码错误，  
使用`vim`定位到该位置，修复报错。
```
$ vim services/nginx/nginx.conf
```
重启程序
```
$ docker-compose restart ecjia-web
```
##### 4. 待补充