* 如何上传自己的网站数据？  
将你的网站数据放置 **www** 目录下即可。
* 访问网站没有权限或者权限不正常怎么办？  
一般情况下不会发生这个问题，这一般为启动容器后上传网站数据可能造成的权限问题。  
你只要```
chown www-data.www-data www/ -R 
```赋予www-data和www-data用户，用户组权限。
* 如何更改php版本，mysql版本？  
编译.env文件，修改PHP_VERSION=你要使用的php版本，MYSQL_VERSION=你要使用的mysql版本。（不建议更改mysql版本，可能会出现mysql数据不兼容丢失的问题）  
* 如何更改http，https，phpmyadmin，mysql的外部端口？  
为了避免端口冲突，http，https，phpmyadmin，mysql的端口号都不为默认值。  
你可以通过编译.env文件，修改WEB_HTTP=http端口号，WEB_HTTPS=https端口号，PHPMYADMIN_PORT=phpmyadmin端口号，MYSQL_PORT=mysql端口号。  
* 我需要调整更改php配置文件，nginx配置文件，mysql配置文件，如何修改？  
php.ini的配置文件在./services/php-fpm/目录，nginx的配置文件在./services/nginx/目录，mysql的配置文件在./services/mysql/目录。  
你只需要修改对应文件，然后重启启动容器即可。  
* 我需要配置https，如何配置，支持吗？  
支持https，你只需要：  
1、将证书放入./services/nginx/ca/目录下。  
2、修改.env文件CRT_NAME=crt文件名（不含后缀），KEY_NAME=key文件名（不含后缀）。