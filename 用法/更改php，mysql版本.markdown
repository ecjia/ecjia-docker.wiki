本程序可快速更改php，mysql版本，且配置简单。  
编辑`.env`文**PHP_VERSION**，**MYSQL_VERSION**字段，来指定你所需要运行的php，mysql版本。  
以下已php5.6，mysql5.7版本为例：
```
PHP_VERSION=5.6    #php5.6版本
MYSQL_VERSION=5.7    #mysql5.7版本
```  
> <font color="red">不建议修改mysql版本</font>，会造成mysql数据丢失问题，请确认版本，启动后不要继续修改。  

嗯，只需要修改环境变量文件，然后启动容器即可：  
``` docker-compose up --build ```
>默认的php,mysql配置文件已经经过优化，可直接使用，如果你需要更改php，mysql设置，请修改  
```
./ecjia-docker/services/php-fpm/    #php配置文件所在路径，存放了各版本php配置文件
./ecjia-docker/services/mysql/my.cnf    #mysql配置文件
```