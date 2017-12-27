默认的 MySQL，PHP，Nginx 配置均做过优化，能保证稳定高效的运行，但是有时候需要修改配置文件，  
本程序可以自定义 MySQL，PHP，Nginx 各个组件的配置。
> 配置文件都配置了**ro**权限，保证了安全性，请放心。
#### 修改 MySQL  配置
1. 编辑 MySQL 配置文件：
```
$ vim services/mysql/my.cnf
```
2. 重启容器后方可生效    
```
$ docker-compose restart
```
#### 修改 PHP 配置文件
```
$ vim services/php-fpm/php.ini-版本号
```
> PHP配置文件目录里包含多个版本的 PHP 的配置文件，通过后缀数字来辨别是哪个版本的 PHP 配置文件：  
如php.ini-5.6为php5.6的的配置。
2. 重启容器后方可生效    
```
$ docker-compose restart
```
#### 修改 Nginx 配置文件
1. 编辑 Nginx 配置文件：
```
$ vim services/nginx/nginx.conf
```
2. 编辑 Nginx 虚拟主机配置文件：
```
$ vim services/nginx/conf.d/default.conf
````
3. 重启容器后方可生效    
```