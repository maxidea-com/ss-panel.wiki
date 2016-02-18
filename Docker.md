# Docker 版本使用说明

## Docker版本地址

https://hub.docker.com/r/maxidea/ss-panel/

本Docker镜像基于官方ubuntu版本，已包含所需的nginx、php、mysql、redis、shadowsocks等安装包和环境。

## Docker版本安装
### 系统要求

1. Docker要求64位的系统且内核版本至少为3.10（如果是Ubuntu 12.04 LTS，则要求内核版本至少是3.13）

2. 磁盘剩余空间2GB以上

### 安装流程

1. 安装docker

    `wget -qO- https://get.docker.com/ | sh`

2. 下载镜像

    `docker pull maxidea/ss-panel`

3. 初次运行镜像

    `docker run -i -t maxidea/ss-panel /bin/bash #运行并进入容器`

    `root@[CONTAINER ID]:/ cd /opt/ss-panel; php xcat createAdmin #创建ss-panel管理员帐户`

    `root@[CONTAINER ID]:/ supervisorctl restart shadowsocks #重启动shadowsocks服务`

    `root@[CONTAINER ID]:/ exit #退出容器`

4. 保存修改到镜像

    `docker commit [CONTAINER ID] maxidea/ss-panel`

5. 再次启动镜像，后台运行，并指定端口对外

    `docker run -d -p 80:80 -p 1025:1025 maxidea/ss-panel`

    vi /var/lib/locales/supported.d/local
写入：

    zh_CN.GBK GBK
    zh_CN.GB2312 GB2312
    zh_CN.GB18030 GB18030