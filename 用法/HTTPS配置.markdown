本容器支持配置HTTPS，并且配置简单。

1. 上传证书文件到`./ecjia-docker/services/nginx/ca/`目录下。
2. 编辑.env文件WEB_HTTPS字段，指定https端口：  
```
WEB_HTTPS=444 #定义https端口号为444
```
3. 编辑.env文件CRT_NAME，KEY_NAME字段，修改为你上传的crt证书，key秘钥的文件名：  
以下假设已经上传证书秘钥文件到目录，证书名server.crt，秘钥为server.key
```
CRT_NAME=server    #crt证书名称，不含后缀名
KEY_NAME=server    #key秘钥名称，不含后缀名
```
4. 启动容器，访问 https://${yoursite}.com    
``` docker-compose up -d ```
> 默认的https配置是按照目前主流的https配置的，支持http2.0和新算法，如您有自定义nginx配置需求，您可修改
`./ecjia-docker/services/nginx/nginx.conf`相关参数，重启容器即可。