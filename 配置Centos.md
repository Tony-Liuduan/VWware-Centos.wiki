## [安装node环境](https://github.com/nodesource/distributions)
```sh 
# 添加官⽅方的yum源
# As root
curl -sL https://rpm.nodesource.com/setup_12.x | bash -
# yum命令安装
yum install -y nodejs
# 查看安装的版本
node -v
```

## 安装git
```sh
yum install -y git
git --version
yum upgrade -y git
yum remove -y git
```

## 安装pm2
```sh
npm install -g  pm2
pm2 -v
```


## [安装Nginx](http://nginx.org/en/linux_packages.html#RHEL-CentOS)
```sh
sudo yum install yum-utils
cd /etc/yum.repos.d
touch nginx.repo
vi nginx.repo
```
```vi
[nginx-stable]
name=nginx stable repo
baseurl=http://nginx.org/packages/centos/$releasever/$basearch/
gpgcheck=1
enabled=1
gpgkey=https://nginx.org/keys/nginx_signing.key
module_hotfixes=true

[nginx-mainline]
name=nginx mainline repo
baseurl=http://nginx.org/packages/mainline/centos/$releasever/$basearch/
gpgcheck=1
enabled=0
gpgkey=https://nginx.org/keys/nginx_signing.key
module_hotfixes=true
```
```sh
sudo yum-config-manager --enable nginx-mainline
sudo yum install nginx
nginx -v
```



## 安装netstat命令
```sh
yum -y install net-tools
```
