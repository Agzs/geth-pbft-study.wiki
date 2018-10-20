## 安装librocksdb.so.4.1的共享库

### 1、clone rocksDB
命令行运行`git clone https://github.com/facebook/rocksdb.git`

### 2、切换到4.1.fb分支，编译
```bash
cd rocksdb
git checkout 4.1.fb
make shared_lib
```

### 3、生成符号链接
注：以下命令需在root模式下进行，使用绝对路径
```bash
ln -fs /*path/to/rocksdb*/librocksdb.so.4.1.0 /usr/local/lib/librocksdb.so
ln -fs /*path/to/rocksdb*/librocksdb.so.4.1.0 /usr/local/lib/librocksdb.so.4
ln -fs /*path/to/rocksdb*/librocksdb.so.4.1.0 /usr/local/lib/librocksdb.so.4.1
ln -fs /*path/to/rocksdb*/librocksdb.so.4.1.0 /usr/local/lib/librocksdb.so.4.1.0
```

### 4、配置新共享库目录（若/etc/ld.so.conf.d/libc.conf存在，无需执行这一步）
共享库文件安装到了/usr/local/lib(很多开源的共享库都会安装到该目录下)或其它"非/lib或/usr/lib"目录下, 那么在执行ldconfig命令前, 还要把新共享库目录加入到共享库配置文件/etc/ld.so.conf中, 如下:
```bash
# cat /etc/ld.so.conf
include ld.so.conf.d/*.conf
# echo "/usr/local/lib" >> /etc/ld.so.conf
```

### 5、运行ldconfig
```bash
# ldconfig
```
### 6、复制头文件
```bash
cd include
cp rocksdb /usr/include/ -r
```