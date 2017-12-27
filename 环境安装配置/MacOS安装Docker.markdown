## MacOS 安装 Docker

### 系统要求

[Docker for Mac](https://docs.docker.com/docker-for-mac/) 要求系统最低为 macOS 10.10.3 Yosemite。如果系统不满足需求，可以安装 [Docker Toolbox](https://docs.docker.com/toolbox/overview/)。

### 安装

#### 1. 使用 Homebrew 安装

[Homebrew](http://brew.sh/) 的 [Cask](https://caskroom.github.io/) 已经支持 Docker for Mac，因此可以很方便的使用 Homebrew Cask 来进行安装：

```bash
$ brew cask install docker
```

#### 2. 手动下载安装

如果需要手动下载，请点击以下链接下载 [Stable](https://download.docker.com/mac/stable/Docker.dmg) 或 [Edge](https://download.docker.com/mac/edge/Docker.dmg) 版本的 Docker for Mac。

如同 macOS 其它软件一样，安装也非常简单，双击下载的 `.dmg` 文件，然后将那只叫 [Moby](https://blog.docker.com/2013/10/call-me-moby-dock/) 的鲸鱼图标拖拽到 `Application` 文件夹即可（其间需要输入用户密码）。
![](_images/install-mac-apps.png)![输入图片说明](https://gitee.com/uploads/images/2017/1222/103143_e7f1b0cc_1661389.png "屏幕截图.png")

### 运行

1. 从应用中找到 Docker 图标并点击运行。  

2. 运行之后，会在右上角菜单栏看到多了一个鲸鱼图标，这个图标表明了 Docker 的运行状态。

![](https://gitee.com/uploads/images/2017/1222/103325_eba9a7b9_1661389.png "屏幕截图.png")

3. 第一次点击图标，可能会看到这个安装成功的界面，点击 "Got it!" 可以关闭这个窗口。

![](https://gitee.com/uploads/images/2017/1222/103452_62d1c048_1661389.png "屏幕截图.png")

以后每次点击鲸鱼图标会弹出操作菜单。

![](https://gitee.com/uploads/images/2017/1222/103436_33aeec35_1661389.png "屏幕截图.png")

4. 启动终端后，通过命令可以检查安装后的 Docker 版本。

```bash
$ docker --version
Docker version 17.10.0-ce, build f4ffd25
$ docker-compose --version
docker-compose version 1.17.0-rc1, build a0f95af
$ docker-machine --version
docker-machine version 0.13.0, build 9ba6da9
```

### 镜像加速
鉴于国内网络问题，后续拉取 Docker 镜像十分缓慢，强烈建议安装 Docker 之后[配置国内镜像加速](配置镜像加速器?parent=环境安装配置)。
