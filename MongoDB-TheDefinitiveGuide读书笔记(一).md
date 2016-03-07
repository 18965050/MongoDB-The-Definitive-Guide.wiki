## Why MongoDB
- 易用: mongodb是一个文档数据库, 使用时不需要先定义schema
- 易扩展: 很方便的进行水平(*scale out*)扩展
- 其他特性: index, 聚合操作, 集合类型(*BSON*), 文件存储等

## 内部结构
MongoDB是一个集合文档(*collection-document*)数据库. 集合对应关系型数据库中的表,文档对应关系型数据库中的记录.

### document
document由类似json格式的字符串组成.
其中,key不能包含\0(*null*)字符.以点号(.)和美元符($)开头的用作特殊用途, 不能拥有重复键

document中数据是大小写敏感(*case sensitive*),类型敏感(*type sensitive*)和排序敏感(*order sensitive*)的.

### collection
collection中的document格式不是固定的(*无schema*).
collection命名规范:
- 不能使用空字符串
- 不能包含\0(*null*)字符
- 不能以system.开头. system是mongodb内部collection
- 名字中不要使用美元符($)保留字

subcollection是用点号(.)进行分割,类似于名词空间的作用.其和父collection(*parent collection*)没有关系. 比如blog.post collection并不表示一定要存在blog collection.

### database
类似于关系型数据库中的database.每个database对应磁盘的中的单独文件.
database命名规范:
- 不能使用空字符串
- 大小写敏感
- 不能包含如下字符: /, \, ., ", *, <, >, :, |, ?, $, (a single space), 或 \0 (null).
- 最多64个字节

mongodb中有一些保留数据库,包括:
- admin: 于认证相关 
- local: 此数据库中数据不会进行复制, 只会存在本地
- config: 当mongodb进行分片(*shard*)启动时,存放分片信息

## Server启动
mongodb server启动命令是$MONGODB_HOME/bin/mongo,需先创建/data/db目录供数据写入(当然,也可通过命令参数 --dbpath 来进行修改). 默认的端口是27017,另外,还会启动一个HTTP server用于管理, 默认的端口为mongo server端口加1000(即28017)

## 数据类型
- null: 可被表示为空值或不存在的字段
- boolean
- number
- string
- date: 自1970年来的毫秒. 不包含时区
- regular express: 使用 / 表示
- array
- embed document
- object id: 可以是任意类型.默认是ObjectId(12位的数字).必须唯一
	![objectid生成规则](attachment/img/1/objectid-generate-rule.png)
- binary data
- code

## Client连接
mongodb客户端是一个javascript解释器.
通常的启动方式为: $MONGODB_HOME/bin/mongo ip:port/dbname
也可以先启动,再连接数据库.
```
mongo --nodb
conn = new Mongo("some-host:30000")
db = conn.getDB("myDB")
```

可以通过help()来查看命令, 通过命令不加小括号查看源码

### 运行脚本
js脚本可以作为mongo命令参数在启动时被运行. 也可以client连接到server后,通过load()命令将脚本加载执行

如果启动时要执行的脚本很多,可以在用户home目录下创建.mongorc.js文件

### 特殊的collection名称
collection可以通过db.<collectionName>方式访问. 但有些特殊的collection名称不能这样访问:比如名称是已存在的方法: 比如有个collection名称为version. 则db.version返回的version()方法的源码.这可以通过db.getCollection("version")方式访问, 也可通过db['version']这种方式访问(*这实际上是JS的知识*)
- 