1. 添加 `non-free` 到 ``/etc/apt/sources.list``

``deb http://deb.debian.org/debian buster main contrib non-free``

2. 更新列表包信息和安装firmware-iwlwifi包
```
apt update
apt install firmware-iwlwifi
```

3. iwlwifi module 支持自动加载，重新插入该模块访问安装的固件(重启也可以)
```
modprobe -r iwlwifi
modprobe iwlwifi
```