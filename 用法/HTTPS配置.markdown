本容器支持配置HTTPS，并且配置简单。

1. 上传证书文件到`./ecjia-docker/services/nginx/ca/`目录下。
2. 如需要修改https端口，请编辑.env文件，
```
$ vim .env
```
修改WEB_HTTPS的参数为您要指定端口，如：  
```
WEB_HTTPS=444 #定义https端口号为444
```
3. 编辑.env文件CRT_NAME，KEY_NAME字段，修改为你上传的crt证书，key秘钥的文件名：  
以下假设已经上传证书秘钥文件到目录，证书名server.crt，秘钥为server.key
```
CRT_NAME=server.crt    #证书名称
KEY_NAME=server.key    #秘钥名称
```
4. 重启容器后方可生效    
```
$ docker-compose restart
```
访问`https://$服务器ip`即可访问（下图为自签证书所以提示不安全）
![输入图片说明](https://gitee.com/uploads/images/2017/1227/094525_60bc39dd_1661389.png "屏幕截图.png")
> 默认的https配置是按照目前主流的https配置的，支持http2.0和新算法。  
  如您有自定义nginx配置需求，您可修改
`./ecjia-docker/services/nginx/nginx.conf`相关参数，重启容器即可。