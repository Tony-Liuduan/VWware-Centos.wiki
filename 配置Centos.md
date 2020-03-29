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


## 安装netstat命令
```sh
yum -y install net-tools
```
