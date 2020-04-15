## Linux架构
应用程序 -> shell+公用函数库(c语言) -> 系统调用API -> 内核
nodejs属于应用程序这一层
nodejs的库不属于公用函数库，只能给js自己用
nodejs是用c++开发的，所以也可以用使用公用函数库

### 单核cpu
当时单核cpu时，同时运行多个程序。使用的是分时，一会处理会这个，一会处理会下一个，来回切换处理

### Lunix架构体系
1. 用户模式
2. 内核模式：**宏内核**


### Lunix内核核心系统
1. 进程管理
   - ps
2. 内存管理
3. 文件系统IO
   - 所有的设备都被当做文件
   - 输入输出是相对于cpu的
4. 设备驱动
5. 网络NetWork
   - 提供TCP、UDP之下的协议


## windows架构体系
1. 用户模式
2. 内核模式：**微内核**NT


## 宏内核微内核
1. 宏内核
   - 可以裁剪
   - 性能较好
2. 微内核


## 权限chmod777
> drwxr-xr-x
> d rwx r-x r-x 
>   u(所有者)、g(所属组)、o(其他⼈组)
首位：-文件 d目录 l硬链接软链接
r-读权限4
w-写权限2
x-执行权限1
7：二进制111
6：二进制110
5：二进制100
所以777对应 111 111 111 对应 rwx rwx rwx



## 硬链接软连接
硬链接 查的是文件句柄
软链接 查的是指向的文件路径位置，这种可以修改文件名使链接失效，硬链接则不行


## Lunix命令
|  | 命令 | 说明 | 
| --- | --- | --- |
| 1 | top | 查看实时进程ps，类似任务管理器 |
| 2 | q | 退出命令 |
| 3 | cmd c | 强制退出 |
| 4 | ln -s a.js a | 创建软链接，类似快捷方式 |
| 5 | netstat -anp \| grep 端口 | 查看端口占用情况<br>lsof -i:8080 |
| 6 | ps aux \| grep node | 查看进程pid |
| 7 | kill pid | 杀进程pid |
| 8 | copy -a source target | 复制 | 
| 9 | mv source target | 复制 | 
| 10 | shutdown -h now | 关机 |
| 11 | find . -name "*.[abc]" | 将目前目录及其子目录下所有延伸档名是 c 的文件列出来<br>* 匹配任意内容<br>? 匹配任意⼀一个字符<br>[] 匹配任意⼀一个中括号内的字符|
| 12 | find . -size +100k | 查找大于100k文件，-小于，+大于，无符号等于 |
| 13 | locate xxx | 搜索文件名命令，在后台数据库中按⽂文件名搜索<br>如果没有命令`yum install mlocate`<br>`updatedb`立刻更更新数据库<locate 比find快，搜索的是数据库不是目录> | 
| 14 | grep --color -C 10 "s" kerberos.exp | 在⽂文件当中匹配符合条件的字符串 |
| 15 | whereis node | 搜索命令所在路路径以及帮助⽂文档所在位置 |
| 16 | which nginx | 在PATH变量指定的路径中，搜索某个系统命令的位置 |
| 17 | zip -r book.zip book | 压缩 |
| 18 | unzip book.zip | 解压 | 
| 19 | tar –czvf a.tar.gz *.jpg | 将⽬目录⾥里里所有jpg⽂文件打包后<br>并且将其⽤用gzip压缩 | 
| 20 | tar –xzvf a.tar.gz | 解压 | 
| 21 | logout | 登出 | 
| 22 | w | 查看登录用户信息 | 
| 23 | last | 查看当前登录记录列表 | 
| 24 | tail -100f xxx.log | grep [关键字] | 查看最近100条记录列表 | 

 




## Lunix管理服务
```sh
systemctl start|stop|status 服务名
```


## scp上传下载
1. 本地启动sshd服务
```sh
sudo /usr/sbin/sshd
#如果报错执行下面这行命令
sudo /usr/bin/ssh-keygen -A
sudo /usr/sbin/sshd
# 检查sshd进程
ps -rf | grep ssh
```
2. 登录远程服务器
3. cd到文件夹路径
4. 执行下面命令
```sh
#下载-在虚拟机上操作
scp -r 下载虚拟机文件名 本地登录用户名@本地ip:~/Desktop
#上传-在虚拟机上操作
scp -r 本地登录用户名@本地ip:上传文件pwd路径 虚拟机存放路径
```



## 查看硬盘占用
* df -lh
### 查看文件夹占用磁盘空间
* du --max-depth=1 -h
### 查看文件大小
* ls -lht



## 网络请求

### wget
> 只支持get请求
```sh
yum install weget
# 下载文件到当前目录，-c 可以支持断点续传
wget -c httpaddress
```

### [curl](http://www.ruanyifeng.com/blog/2019/09/curl-reference.html)
> curl可以支持get post模拟请求
```sh
# 发送 get 请求
curl https://www.example.com
# 发送 post 请求
curl -d'login=emma＆password=123'-X POST https://google.com/login
# -o 表示output下载
curl httpaddress -o filename
```
