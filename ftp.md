由于git lfs有带宽限制，所以改用ftp

### 搭建FTP服务器
* 1.安装vsftpd软件包
```bash
sudo apt-get update
sudo apt-get install vsftpd
```
* 2.打开配置文件
```bash
vim /etc/vsftpd.conf
```

* 3.修改参数
在末尾添加
```bash
#设置ftp根目录的位置,这个文件我们稍后自己创建，路径可自定义
local_root=/home/XXX/myftp
```
然后创建相应的文件夹

* 4.重启vsftpd
```bash
sudo /etc/init.d/vsftpd restart
```
* 5.添加ftp用户

将用户目录设置为我们上面的ftp根目录每，用户名为`ftpuser`
```bash
sudo useradd -d /home/XXX/myftp ftpuser
```
设置`ftpuser`的用户密码
```bash
sudo passwd ftpuser
```
* 6.创建需要的文件，设置文件夹权限

创建用户文件夹，设置权限
```bash
mkdir /home/XXX/myftp
```
权限设置可以根据使用场景来设置，比如下面建两个文件夹，一个download只允许读取，upload允许写和读
```bash
chmod 755 /home/XXX/myftp
cd /home/XXX/myftp
mkdir upload
chmod 755 upload
mkdir download
chmod 555 download
```

* 7.错误解决
如果登录出现530错误：
```bash
vim /etc/pam.d/vsftpd
```
注释掉`#auth  required pam_shells.so`

### 客户端登录


[参考](https://www.cnblogs.com/dupengcheng/p/6790143.html)