# 步骤
# 线刷joyo1双系统进emmc
# 手机遥控器配置，参考链接
[https://www.right.com.cn/forum/thread-2859748-1-1.html](https://www.right.com.cn/forum/thread-2859748-1-1.html)
docker镜像加速,参考链接
[https://aisoa.cn/post-3253.html](https://aisoa.cn/post-3253.html)
修改
Addons\service.system.docker\system.d\service.system.docker.service
> [Unit]
> Description=Docker Application Container Engine
> Documentation=https://docs.docker.com
> After=network.target

> [Service]
> Type=notify
> Environment=PATH=/bin:/sbin:/usr/bin:/usr/sbin:/storage/.kodi/addons/service.system.docker/bin
> ExecStartPre=/storage/.kodi/addons/service.system.docker/bin/docker-config
> EnvironmentFile=-/storage/.kodi/userdata/addon_data/service.system.docker/config/docker.conf
> ExecStart=/storage/.kodi/addons/service.system.docker/bin/dockerd --exec-opt native.cgroupdriver=systemd \
>                                                                   --log-driver=journald \
>                                                                   **--registry-mirrors=https://************.mirror.aliyuncs.com \**
>                                                                   --group=root \
>                                                                   $DOCKER_DAEMON_OPTS \
>                                                                   $DOCKER_STORAGE_OPTS
> ExecReload=/bin/kill -s HUP $MAINPID
> TasksMax=8192
> LimitNOFILE=1048576
> LimitNPROC=1048576
> LimitCORE=infinity
> TimeoutStartSec=0
> Restart=on-abnormal

> [Install]
> WantedBy=multi-user.target
> Alias=docker.service

docker插件：
ADGUARD
aria2
op