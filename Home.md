# 步骤
# 线刷joyo1双系统进emmc
# 手机遥控器配置
参考链接
[https://www.right.com.cn/forum/thread-2859748-1-1.html](https://www.right.com.cn/forum/thread-2859748-1-1.html)
# docker镜像加速
参考链接
[https://aisoa.cn/post-3253.html](https://aisoa.cn/post-3253.html)
修改文件
> Addons\service.system.docker\system.d\service.system.docker.service
`ExecStart=/storage/.kodi/addons/service.system.docker/bin/dockerd --exec-opt native.cgroupdriver=systemd \
                                                                  --log-driver=journald \
                                                                  **--registry-mirror=https://*******.mirror.aliyuncs.com \**
                                                                  --group=root \
                                                                  $DOCKER_DAEMON_OPTS \
                                                                  $DOCKER_STORAGE_OPTS`
docker插件：
ADGUARD
aria2
op