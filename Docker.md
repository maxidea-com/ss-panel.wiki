# Docker 版本使用说明

## Docker版本地址

https://hub.docker.com/r/maxidea/ss-panel/

本Docker镜像基于官方ubuntu版本，已包含所需的nginx、php、mysql、redis、shadowsocks等安装包和环境。

## Docker版本安装
### 系统要求

1) Docker要求64位的系统且内核版本至少为3.10（如果是Ubuntu 12.04 LTS，则要求内核版本至少是3.13）

2) 磁盘剩余空间2GB以上

### 安装流程

1) 安装docker

    wget -qO- https://get.docker.com/ | sh

2) 下载镜像

    docker pull maxidea/ss-panel

3) 初次运行镜像

    docker run -d -P maxidea/ss-panel

    docker ps #看容器是否正常启动，例如：
_    **CONTAINER ID**        IMAGE               COMMAND                  CREATED             STATUS              PORTS                                                                                                                       NAMES_
    _**90d665f94787**        maxidea/ss-panel    "/usr/bin/supervisord"   13 seconds ago      Up 12 seconds       0.0.0.0:32777->80/tcp, 0.0.0.0:32776->1025/tcp, 0.0.0.0:32775->1026/tcp, 0.0.0.0:32774->1027/tcp, 0.0.0.0:32773->1028/tcp   nostalgic_stonebraker_

    docker exec -i -t <CONTAINER ID> /bin/bash #进入容器, CONTAINER ID样例里为90d665f94787

    root@[CONTAINER ID]:/ cd /opt/ss-panel; php xcat createAdmin #创建ss-panel管理员帐户

_    add admin/ 创建管理员帐号.....Enter your email/输入管理员邮箱: 123@qq.com_
    _Enter password for: 123@qq.com / 为 123@qq.com 添加密码 123_
    _Email: 123@qq.com, Password: 123! Press [Y] to create admin..... 按下[Y]确认来确认创建管理员账户..... Y_

    root@[CONTAINER ID]:/ supervisorctl restart shadowsocks #重启动shadowsocks服务

    root@[CONTAINER ID]:/ service nginx restart

    root@[CONTAINER ID]:/ exit #退出容器

4) 保存修改到镜像

    docker commit <container_id> maxidea/ss-panel

5) 再次启动镜像，后台运行，并指定端口对外

    docker run -d -p 80:80 -p 1025:1025 maxidea/ss-panel