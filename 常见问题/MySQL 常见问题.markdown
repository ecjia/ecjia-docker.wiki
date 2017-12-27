> 一般情况下建议通过 phpMyAdmin 程序进行操作

以下操作需要进入容器内部，只需要一条命令：
```
$ docker container exec -it ecjiadocker_ecjia-db_1 /bin/bash
```
##### 1. 导入数据库：
```
$ mysqldump -u用户名 -p 数据库名 > 数据库名.sql
```
##### 2. 导出数据库：
```
$ mysql -u用户名 -p 数据库名 < 数据库名.sql
```
##### 3. 更改表引擎：
```
$ alter table 表名 engine=引擎;
```
在操作前，先查看下表引擎 ```show create table 表名```;
##### 4. 批量修改表引擎：
```
$ SELECT CONCAT('ALTER TABLE ',表名,' ENGINE=替换后引擎;') FROM information_schema.tables WHERE table_schema="数据库名" AND ENGINE="替换前引擎";
```
##### 5. 重置 MySQL 密码
```
$ sudo service mysql stop  #停止mysql服务
$ sudo mysqld_safe --skip-grant-tables --skip-networking &    #安全模式启动mysql，--skip-networking可以避免远程无密码登录mysql。
$ mysql -u root  #登录mysql，无需密码
$ mysql> use mysql;  
  mysql> update user set password=PASSWORD("新密码") where User='root';  
  mysql> flush privileges;  
```