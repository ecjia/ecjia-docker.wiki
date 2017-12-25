## Windows 10 PC 安装 Docker CE

### 系统要求

[Docker for Windows](https://docs.docker.com/docker-for-windows/install/) 支持 64 位版本的 Windows 10 Pro，且必须开启 Hyper-V。

### 安装

点击以下链接下载 [Stable](https://download.docker.com/win/stable/Docker%20for%20Windows%20Installer.exe) 或 [Edge](https://download.docker.com/win/edge/Docker%20for%20Windows%20Installer.exe) 版本的 Docker for Windows。

下载好之后双击 Docker for Windows Installer.exe 开始安装。

### 运行

在 Windows 搜索栏输入 Docker 点击 Docker for Windows 开始运行。  
![输入图片说明](https://gitee.com/uploads/images/2017/1221/165110_a86de5f3_1661389.png "屏幕截图.png")  
Docker CE 启动之后会在 Windows 任务栏出现鲸鱼图标。  
![输入图片说明](https://gitee.com/uploads/images/2017/1221/165014_820c0032_1661389.png "屏幕截图.png")  
等待片刻，点击 Got it 开始使用 Docker CE。  
![输入图片说明](https://gitee.com/uploads/images/2017/1221/164909_c19774e3_1661389.png "屏幕截图.png")

### 镜像加速
鉴于国内网络问题，后续拉取 Docker 镜像十分缓慢，强烈建议安装 Docker 之后[配置国内镜像加速](配置镜像加速器?parent=环境安装配置)。