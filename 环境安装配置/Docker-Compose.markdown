## Docker Compose

Docker Compose 是 Docker 官方编排（Orchestration）项目之一，负责快速在集群中部署分布式应用。  
Compose 支持  `Linux,OSX,Windows`三大平台， **Docker for Mac 、Docker for Windows**  自带 docker-compose 二进制文件，安装 Docker 之后可以直接使用。  
```
$ docker-compose --version    #查看docker版本
docker-compose version 1.17.1, build 6d101fb
```
### Linux 系统：  
##### PIP 安装  
注： x86_64 架构的 Linux 建议按照上边的方法下载二进制包进行安装，如果您计算机的架构是 ARM (例如，树莓派)，再使用 pip 安装。
这种方式是将 Compose 当作一个 Python 应用来从 pip 源中安装。  
执行安装命令：
```
$ sudo pip install -U docker-compose
```
可以看到类似如下输出，说明安装成功。
```
Collecting docker-compose
  Downloading docker-compose-1.17.1.tar.gz (149kB): 149kB downloaded
Successfully installed docker-compose cached-property requests texttable websocket-client docker-py dockerpty six enum34 backports.ssl-match-hostname ipaddress
```
### Compose 命令说明
docker-compose 命令的基本的使用格式是
```
$ docker-compose [-f=<arg>...] [options] [COMMAND] [ARGS...]
```
>执行 docker-compose [COMMAND] --help 或者 docker-compose help [COMMAND] 可以查看具体某个命令的使用格式。  
 
- build  
格式为
``` docker-compose build [options] [SERVICE...]  ```  
构建（重新构建）项目中的服务容器。  
- down  
此命令将会停止 up 命令所启动的容器，并移除网络。  
- images   
列出 Compose 文件中包含的镜像。  
- ps  
格式为 
``` docker-compose ps [options] [SERVICE...] ```  
列出项目中目前的所有容器。  
- restart  
格式为 
``` docker-compose restart [options] [SERVICE...] ```  
重启项目中的服务。  
- up  
格式为 
``` docker-compose up [options] [SERVICE...] ```    
这里是列表文本该命令十分强大，它将尝试自动完成包括构建镜像，（重新）创建服务，启动服务，并关联服务相关容器的一系列操作。  
默认情况，docker-compose up启动的容器都在前台，控制台将会同时打印所有容器的输出信息。
如果使用 docker-compose up -d，将会在后台启动并运行所有的容器。
- version
格式为 ``` docker-compose version ```。  
打印版本信息。