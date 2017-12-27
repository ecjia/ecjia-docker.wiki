## 使用脚本一键安装
Docker 官方为了简化安装流程，提供了一套便捷的安装脚本，_CentOS，Ubuntu_ 系统上可以使用这套脚本安装：
#### 1. 脚本安装
``` 
$ curl -fsSL get.docker.com -o get-docker.sh
$ sudo sh get-docker.sh --mirror Aliyun
```
执行这个命令后，脚本就会自动的将一切准备工作做好，并且把 Docker CE 安装在系统中。

#### 2. 启动 Docker CE  
- 对于使用 systemd 作业系统的启动并设置开机自启：
```
$ sudo systemctl enable docker
$ sudo systemctl start docker
```
- 对于使用 init 作业系统的启动并设置开启自启：
```
$ sudo chkconfig docker on
$ sudo service docker restart
```
> 建议生产环境下手动安装
## CentOS 安装 Docker CE：

Docker CE 支持 64 位版本 CentOS 7，并且要求内核版本不低于 3.10。  
#### 1. 卸载旧版本： 
```bash
$ sudo yum remove docker docker-common docker-selinux docker-engine
```
#### 2. yum安装：
- 添加源
```bash
$ sudo yum-config-manager --add-repo https://mirrors.ustc.edu.cn/docker-ce/linux/centos/docker-ce.repo
```
- 安装 Docker ce
```bash
$ sudo yum makecache fast && sudo yum install docker-ce
```
#### 3. 启动 Docker CE并设置为开机自启
```bash
$ sudo systemctl enable docker && sudo systemctl start docker
```  

#### 4. 建立 docker 用户组 
```bash
$ sudo groupadd docker
$ sudo usermod -aG docker $USER
```
> 鉴于国内网络问题，后续拉取 Docker 镜像十分缓慢，强烈建议安装 Docker 之后[配置国内镜像加速](配置镜像加速器?parent=环境安装配置)。
## Ubuntu 安装 Docker CE: 
 
Docker CE支持 Artful 17.10,Zesty 17.04,Xenial 16.04 (LTS),Trusty 14.04 (LTS)统版本。  
#### 1. 卸载旧版本：
```bash
$ sudo apt-get remove docker docker-engine docker.io
```
#### 2. apt安装： 
- 添加软件源GPG密钥（为了确认所下载软件包的合法性）
```bash
curl -fsSL https://mirrors.ustc.edu.cn/docker-ce/linux/debian/gpg | sudo apt-key add -
```
- 添加源
```shell
$ sudo add-apt-repository \
$ "deb [arch=amd64] https://mirrors.ustc.edu.cn/docker-ce/linux/$(. /etc/os-release; echo "$ID") $(lsb_release -cs) stable"
```
- 安装 Docker CE
```sh
$ sudo apt-get update && sudo apt-get install docker-ce
```
#### 3. 启动 Docker CE 并设置为开机自启
```sh
$ sudo chkconfig docker on && sudo serivce docker restart
```  
#### 4. 建立 docker 用户组 
```shell
$ sudo groupadd docker
$ sudo usermod -aG docker $USER
```
> 鉴于国内网络问题，后续拉取 Docker 镜像十分缓慢，强烈建议安装 Docker 之后[配置国内镜像加速](配置镜像加速器?parent=环境安装配置)。
