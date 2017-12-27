#### 使用说明：请复制env-example为`.env`后进行修改 :blush:   

| name | 说明 |
| ---------- | ---------- |
| PHP_VERSION | PHP 版本 |
| MYSQL_VERSION | MySQL 版本 |
| MYSQL_PORT | MySQL 外部访问端口 |
| PHPMYADMIN_PORT | phpMyAdmin 外部访问端口  |
| WEB_HTTP | HTTP 端口 |
| WEB_HTTPS | HTTPS 端口 |
| CRT_NAME | crt 证书文件名称 |
| KEY_NAME | key 秘钥文件名称 |
其中`crt`为`Certificate`即证书文件，`key`为`Private Key`即私钥。  
> MYSQL_PORT参数说明：  
这个参数为 MySQL 外网访问端口，内网访问扔为默认的3306端口。  
一般情况下，安装网站程序在填写端口时，如使用的是内网地址，在安装程序的时候请填写3306。  

 **示例文件：**
```   
//变量模板  
//使用时复制此文件为.env  
PHP_VERSION=5.6    //56 对应php版本php5.6
MYSQL_VERSION=5.6    //5.6 对应mysql版本5.6
MYSQL_PORT=3306    
PHPMYADMIN_PORT=8080
WEB_HTTP=80
WEB_HTTPS=443
CRT_NAME=server    //crt证书文件名称
KEY_NAME=server    //crt证书文件名称
```
> 不建议更改 MySQL 版本，请在启动程序前选定 MySQL 版本后不再修改。