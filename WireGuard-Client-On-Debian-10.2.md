WireGuard Client

```
sudo -i
echo "deb http://deb.debian.org/debian/ unstable main" > /etc/apt/sources.list.d/unstable.list
printf 'Package: *\nPin: release a=unstable\nPin-Priority: 90\n' > /etc/apt/preferences.d/limit-unstable
apt update && apt install wireguard-dkms wireguard-tools openresolv
```

导入配置文件

```
sudo install -o root -g root -m 600 <username>.conf /etc/wireguard/wg0.conf
```

```
开启
sudo wg-quick up wg0

关闭
sudo wg-quick down wg0

开机启动
sudo systemctl enable wg-quick@wg0

验证连接
sudo wg show
```