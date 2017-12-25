默认的php，mysql，nginx配置均做过优化，能保证稳定高效的运行，但是有时候需要修改配置文件，本程序可以自定义php，mysql，nginx各个组件的配置。
你只需要修改对应配置文件：
```
./ecjia-docker/services/mysql/my.cnf    #mysql配置文件
./ecjia-docker/services/nginx/nginx.conf    #nginx配置文件
./ecjia-docker/services/nginx/conf.d/    #虚拟主机配置文件目录
./ecjia-docker/services/php/    #php配置文件目录
```
>1. php配置文件目录里包含多个版本的php的配置文件，通过<font color="red">后缀数字</font>来辨别是哪个版本的php配置文件：  
如php.ini-5.6为php5.6的的配置。
>2. my.cnf配置文件谨慎修改，目前通用与mysql5.5，5.6,5.7，不当的修改可能导致容器无法启动mysql。
>3. 配置文件都配置了**ro**权限，保证了安全性，请放心。