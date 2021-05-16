# 步骤
# 线刷joyo1双系统进emmc
# 手机遥控器配置
参考链接
[https://www.right.com.cn/forum/thread-2859748-1-1.html](https://www.right.com.cn/forum/thread-2859748-1-1.html)
# docker镜像加速
参考链接
[https://blog.csdn.net/qq_43570369/article/details/91062794](https://blog.csdn.net/qq_43570369/article/details/91062794)

[https://aisoa.cn/post-3253.html](https://aisoa.cn/post-3253.html)

修改文件
> Addons\service.system.docker\system.d\service.system.docker.service
`ExecStart=/storage/.kodi/addons/service.system.docker/bin/dockerd --exec-opt native.cgroupdriver=systemd \
                                                                  --log-driver=journald \
                                                                  --registry-mirror=https://*******.mirror.aliyuncs.com \
                                                                  --group=root \
                                                                  $DOCKER_DAEMON_OPTS \
                                                                  $DOCKER_STORAGE_OPTS`
然后在SSH中运行命令
`systemctl daemon-reload`
`systemctl restart docker`
再执行命令查看配置是否生效
`docker info`

# docker插件安装
## ADGUARD
## aria2
* p3terx/aria2-pro`
* ariang
## op
* unifreq/openwrt-aarch64
op安装
https://blog.csdn.net/engineerlzk/article/details/102918772
https://www.right.com.cn/forum/thread-4035785-1-1.html
单臂主路由设置
https://www.right.com.cn/forum/thread-4001710-1-1.html
添加vlan wan口

不添加vlan
https://www.right.com.cn/forum/thread-4001886-1-1.html
https://koolshare.cn/thread-118182-1-1.html

* kanshudj/n1-openwrtgateway
## iobroker
https://hub.docker.com/r/duffbeer2000/iobroker
https://github.com/buanet/ioBroker.docker
## homeassistant
https://www.right.com.cn/forum/forum.php?mod=viewthread&tid=3216239&extra=page%3D3%26filter%3Dtypeid%26typeid%3D21
## nodered/node-red

## transmission
* linuxserver/transmission
### webui
https://github.com/ronggang/transmission-web-control/wiki/Linux-Installation-CN
### 完成下载脚本
【todo】https://github.com/ronggang/transmission-web-control/wiki/About-script-torrent-done-filename
## filebrowser
* filebrowser/filebrowser

https://filebrowser.org/installation

# 导航页面
## webStack
基于wordpress的主题
https://www.iowen.cn/wordpress-version-webstack/?tdsourcetag=s_pcqq_aiomsg
### wordpress安装
https://www.right.com.cn/forum/thread-4068670-1-1.html
无法连接到数据库，ToDo
## heimdall
linuxserver/heimdall:arm64v8
# 外网访问
## zerotier
https://post.smzdm.com/p/a8394x07/