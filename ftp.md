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
命令行执行ftp IP地址登录，如下：
```bash
******************************************************************************** 19:22:39
ethtest@aguan-VirtualBox:~$ ftp XXX.XX.XXX.XX
Connected to XXX.XX.XXX.XX.
220 (vsFTPd 3.0.3)
Name (XXX.XX.XXX.XX:ethtest): agzs
331 Please specify the password.
Password:
230 Login successful.
Remote system type is UNIX.
Using binary mode to transfer files.
ftp> ls
500 Illegal PORT command.
ftp: bind: Address already in use
```
发现提示错误，[错误原因](http://blog.sina.com.cn/s/blog_5cdb72780100jwjt.html)，可更改模式解决，如下：
```bash
ftp> passive mode
Passive mode on.
ftp> ls
227 Entering Passive Mode (XXX,XX,XXX,XX,XX,XX)
150 Here comes the directory listing.
dr-xr-xr-x    2 1000     1000         4096 Dec 01 20:19 download
drwxr-xr-x    2 1000     1000         4096 Dec 01 20:17 upload
226 Directory send OK.
```
使用`lcd`设置本地目录，用于不保存ftp下载的文件，如下：
```bash
ftp> lcd /home/ethtest/testftp/
Local directory now /home/ethtest/testftp
```
打开到文件的存放目录，使用`get XXX`下载文件，如下：
```bash
ftp> cd download
250 Directory successfully changed.
ftp> ls
227 Entering Passive Mode (XXX,XX,XXX,XX,XX,XX)
150 Here comes the directory listing.
-rw-r--r--    1 0        0        271541359 Dec 01 20:19 gopath.zip
226 Directory send OK.
ftp> get gopath.zip
local: gopath.zip remote: gopath.zip
227 Entering Passive Mode (XXX,XX,XXX,XX,XX,XX)
150 Opening BINARY mode data connection for gopath.zip (271541359 bytes).
226 Transfer complete.
271541359 bytes received in 22.89 secs (11.3152 MB/s)
```
退出ftp
```bash
ftp> exit
221 Goodbye.
```

[参考](https://www.cnblogs.com/dupengcheng/p/6790143.html)