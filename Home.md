Welcome to the VWware-Centos wiki!
# VWware

## [下载VWware](https://my.vmware.com/cn/web/vmware/info/slug/desktop_end_user_computing/vmware_fusion/11_0)

1. 下载
2. 安装
3. 百度 wmware sn 新鲜，get password

## [下载Centos](http://isoredirect.centos.org/centos/7/isos/x86_64/)
1. 下载，可以选择[aliyun镜像](http://mirrors.aliyun.com/centos/7.7.1908/isos/x86_64/)比较快，建议安装mini版本，DVD ISO这个是带有图形界⾯面的版本。Minimal ISO 不不带图形界⾯面
2. 在虚拟机上安装Centos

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


4. 查看登录用户密码
```sh
cd /etc
cat shadow
```
4. 检查ip命令
```sh
ip addr
```
3. 网络配置固定ip
```sh
cd /etc/
```
4. 启动网络
```sh
ifup 
```
5. 查看进程目录：pid
```sh
cd /proc
ls
```
6. 查看日志目录：log
```sh
cd /var/log
```
7. 查看用户安装命令
```sh
cd /usr/bin
```

## 配置Centos
1. 安装node环境
```sh
```
