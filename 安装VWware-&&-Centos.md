Welcome to the VWware-Centos wiki! 

## [下载VWware](https://my.vmware.com/cn/web/vmware/info/slug/desktop_end_user_computing/vmware_fusion/11_0)

1. 下载
2. 安装
3. 百度 wmware sn 新鲜，get password

## [下载Centos](http://isoredirect.centos.org/centos/7/isos/x86_64/)
1. 下载，可以选择[aliyun镜像](http://mirrors.aliyun.com/centos/7.7.1908/isos/x86_64/)比较快，建议安装mini版本，DVD ISO这个是带有图形界⾯面的版本。Minimal ISO 不不带图形界⾯面
2. 在虚拟机上安装Centos
3. 虚拟机网络配置为桥连接，在设置网络中配置


## 初见Centos
0. 默认root用户登录
1. 查看超级管理员目录
```sh
cd /root
```
2. 查看用户目录
```sh
cd /home
```
3. 切换用户
```sh
cd /home
ls
su 用户名
```
4. 查看系统程序
```sh
cd /bin
```
5. 查看引导文件，不要动，千万不要碰，否则系统会无法启动
```
cd /boot
```
6. 查看设备文件
```
cd /dev
```
7. 查看配置文件，类似windows注册表
```sh
cd /etc
## 系统启动初始化文件
cat rc.d 
## shadow保存的是系统秘钥，用于攻击计算机
cat shadow
## 查看当前系统所有用户名
cat passwd
## nginx配置文件
cd nginx/
```
8. 检查ip命令
```sh
ip addr
```
9. **网络配置固定ip**
> 目前按照下面的配置没有折腾好，暂且不配置固定ip仅仅设定 ONBOOT=yes BOOTPROTO=dhcp，然后重启init 6，ok，ping 58.com，能run
```sh
cd /etc/sysconfig/network-scripts/
pwd
ls
## 查找网卡，网卡是ifcfg开头的文件
## 本地回环地址：`127.0.0.1/8` 或 `::1/128` 存放在ifcfg-lo文件中
cat ifcfg-lo 
## 查看ip，查看对应的本机网卡，比如：ens33对应ifcfg-ens33
ip addr
vi ifcfg-ens33
## 开始编辑网络配置文件，输入i
## 无论如何都要保证：ONBOOT=yes
## 修改BOOTPROTO=none，自动获取ip：BOOTPROTO=dhcp
## 配置你想要的ip地址：IPADDR=192.168.1.11
## 配置子网掩码：PREFIX=24
## 配置网关：GATEWAY=192.168.1.1
## 配置DNS：DNS1=192.168.1.1
## MAC查看网关：系统偏好设置/网络/高级/TCPIP/路由器
## 路由器内置DNS转发程序，所以DNS和网关地址相同
## 激活网卡
ifup ens33
## 关闭网卡，不要操作！！!
ifdown ens33
```
10. 查看进程目录：pid
```sh
cd /proc
ls
## 可以查看cpu和内存使用情况
cat cpuinfo
cat meminfo
```
11. 查看日志目录：log
```sh
cd /var/log
```
12. 查看用户安装命令
```sh
cd /usr/bin
```
13. **远程登录虚拟机**
```sh
ssh root@虚拟机ip
```
这样就能愉快的使用本机终端操控了
14. 0.0.0.0 和 127.0.0.1 区别
服务器在网络中会配置监听访问权限
- 0.0.0.0标记本台服务器可以让所有人访问
- 127.0.0.1标记只有本机用户可以访问
- 192.168.*.*标记只有192.168网段用户可以访问
15. 系统启动重启
```sh
## 关机
init 0
## 系统重启
init 6
```
16. 创建用户
```sh
useradd testuser  创建用户testuser
passwd testuser  给已创建的用户testuser设置密码
# 新创建的用户会在/home下创建一个用户目录testuser
usermod --help  修改用户这个命令的相关参数
userdel testuser  删除用户testuser
rm -rf testuser  删除用户testuser所在目录
su testuser
su root
```

