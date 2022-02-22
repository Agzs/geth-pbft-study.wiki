1. 安装protoc

下载连接： https://github.com/protocolbuffers/protobuf/releases 

选择相应的版本下载并解压到指定目录
```
unzip protoc-3.7.1-linux-x86_64.zip -d /usr/local/go
```

2. 安装protoc-gen-go（golang安装版本）

下载链接：https://github.com/golang/protobuf/releases

选择相应的版本下载并安装到`GOBIN`目录
```
go install github.com/golang/protobuf/protoc-gen-go
```

3. 后期不同go版本对应不同的protoc和protoc-gen-go