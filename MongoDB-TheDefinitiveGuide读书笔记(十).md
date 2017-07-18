## 应用管理
### 启动mongodb
mongod 启动参数如下:
- --dbpath: 数据路径. 默认是/data/db. 启动时会在此路径下生成mongod.lock文件
- --port: 端口号. 默认为27017
- --fork: 后台启动. 由于journal方式首次启动mongod时会先生成journal文件, 对于某些文件系统(ext2,ext3等)比较耗时.因此可以考虑后台启动
- --logpath: 日志记录路径文件.mongodb每次启动会覆盖原有的文件,因此强烈建议和--logappend参数一起使用
- --directoryperdb: 将每个数据数放在自己的目录下
- --config/-f: 使用config配置文件.配置文件采用属性文件的配置格式.

### 停止mongodb
运行如下命令:
```
use admin	#切换到admin数据库
db.shutdownServer()	#关闭数据库
```
这种方式对于replicaSet集群数据库关闭可能会失败(比如secondary 节点挂了, 不能通过primary节点的情况). 可以通过如下命令强制关闭:
```
db.adminCommand({"shutdown" : 1, "force" : true})
```
这相当于发出了SIGINT(kill -2)或SIGTERM(kill)信号

### 安全
启动有一些关于安全的参数:
- --bind_ip: 运行指定的ip连接,多IP用逗号分隔
- --nohttpinterface: 默认情况下, mongod还会启动一个http server(端口号为 --port指明的端口号+1000)用于服务管理. 可以通过这个参数关闭此管理服务
- --nounixsocket: 关闭unix socket连接. 这样client api不能连接
- --noscripting: 禁止服务端JavaScript执行

### 加密

### 日志
默认情况下,log的级别为debug级别(logLevel为0), 足够我们进行日志分析. 注意启动不要加上--quiet参数(此参数不会进行日志打印).
有时候,我们在定位问题时需要更详细的信息. 我们可以调高日志级别(级别为0~5.级别5日志最详细, 包括每次的请求处理.)
```
db.adminCommand({"setParameter" : 1, "logLevel" : 3})
```
注意使用完后调回原先的logLevel

我们也可以使用profilingLevel来记录当条件满足时, 进行日志记录
```
db.setProfilingLevel(1, 500)	#当操作>=500ms时,日志记录
db.setProfilingLevel(0)		#关闭profiling功能
```

## 监控MongoDB
使用Mongo Monitoring Service(MMS)工具来实现监控(这部分内容未研究)

## 数据备份
文件拷贝  
使用mongodump


