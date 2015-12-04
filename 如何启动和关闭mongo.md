官方文档：https://docs.mongodb.org/manual/tutorial/manage-mongodb-processes/

##启动

默认情况下，mongo 数据存储在 /data/db 里面. windows 系统是 c:\data\db。默认的端口(port) 27017

### 采用默认配置启动

```
mongod
```

### 指定数据目录启动

指定的目录，需要具有读写权限。

```
mongod --dbpath /srv/mongodb/
```

### 指定端口

```
mongod --port 12345
```

### 后台运行

```
mongod --fork --logpath /var/log/mongodb.log
```

更多运行配置 https://docs.mongodb.org/manual/administration/configuration/

##关闭

### 使用 shutdownSever()

登录 mongo 

```
use admin
db.shutdownServer()
```

### 使用 --shutdown

```
mongod --shutdown
```

### CTRL-C

当采用非 --fork 的形式，可以直接 Control-C 关闭进程

### 使用 kill

但不要用 kill -9

```
kill <mongod process ID>
```


