## Sharding
MongoDB Sharding由三种角色的节点组成:
- shard server: mongod 实例，用于存储实际的数据块，实际生产环境中一个shard server角色可由几台机器组个一个relica set承担，防止主机单点故障
- config server: mongod 实例，存储了整个 Cluster Metadata，其中包括 chunk 信息.一般, config集群有3个节点组成,这3个config 节点并非是一个 replica set。它们的数据同步是由 mongos 执行两阶段提交来保证的。config 节点一定程度上实现了高可用。在一个或两个节点发生故障时，config 集群会变成只读。但此时，整个 sharding 集群仍然可以正常读写数据。只是无法进行数据迁移和自动均衡而已。
- router server: mongos 实例，前端路由，客户端由此接入，且让整个集群看上去像单一数据库，前端应用可以透明使用。

![sharding 架构图](attachment/img/8/sharding-architecture.png)

### 配置
1. 准备工作: 创建相应的路径. 比如:

	```
	mkdir -p /data/db/sh/config1
	mkdir -p /data/db/sh/config2
	mkdir -p /data/db/sh/config3
	
	mkdir -p /data/db/sh/logs
	
	mkdir -p /data/db/sh/shard1
	mkdir -p /data/db/sh/shard2
	mkdir -p /data/db/sh/shard3
	```
2. 创建config server 配置文件. 比如:
	
	```
	sh-config-1.conf:
	
	dbpath=/data/db/sh/config1   #数据存放目录
	logpath=/data/db/sh/logs/config1.log  #日志文件目录
	port=5011  #端口号

	sh-config-2.conf:
	
	dbpath=/data/db/sh/config2   #数据存放目录
	logpath=/data/db/sh/logs/config2.log  #日志文件目录
	port=5012  #端口号

	sh-config-3.conf:
	
	dbpath=/data/db/sh/config3   #数据存放目录
	logpath=/data/db/sh/logs/config3.log  #日志文件目录
	port=5012  #端口号
	```
3. 启动config server. 比如:

	```
	mongod --configsvr -f ../sh/sh-config-1.conf
	mongod --configsvr -f ../sh/sh-config-2.conf
	mongod --configsvr -f ../sh/sh-config-3.conf
	```
4. 创建shard server 配置文件. 比如:

	```
	sh-shard-1.conf:
	
	dbpath=/data/db/sh/shard1   #数据存放目录
	logpath=/data/db/sh/logs/shard1.log  #日志文件目录
	port=7011  #端口号

	sh-shard-2.conf:
	
	dbpath=/data/db/sh/shard2   #数据存放目录
	logpath=/data/db/sh/logs/shard2.log  #日志文件目录
	port=7012  #端口号

	sh-shard-3.conf:
	
	dbpath=/data/db/sh/shard3   #数据存放目录
	logpath=/data/db/sh/logs/shard3.log  #日志文件目录
	port=7013  #端口号
	```
5. 启动shard server. 比如:

	```
	mongod --shardsvr -f ../sh/sh-shard-1.conf
	mongod --shardsvr -f ../sh/sh-shard-2.conf
	mongod --shardsvr -f ../sh/sh-shard-3.conf
	```
6. 配置router server配置文件,route server不需要配置dbpath. 比如:

	```
	sh-router.conf
	
	#router不需要dbpath
	#dbpath=/data/db/sh/route
	logpath=/data/db/sh/logs/router.log  #日志文件目录
	port=6010  #端口号
	```
7. 启动router server. 比如:

	```
	mongos --configdb config-1:5011,config-2:5012,config-3:5013 -f ../sh/sh-router.conf
	```
7. 启动client, 进行sharding配置

	```
	mongo --port 6010
	```
8. 进入mongo shell后,运行命令,添加shard server.这里未考虑repli-set情况, 实际正式环境需要复制集群配置. 比如:

	```
	sh.addShard("localhost:7011");
	sh.addShard("localhost:7012");
	sh.addShard("localhost:7013");
	```
9. 配置允许分区的数据. 比如:

	```
	sh.enableSharding("users")
	```
10. 根据collection中的分区键,分区collection. 分区键必须是索引字段. 比如:

	```
	db.users.ensureIndex({"username" : 1})
	sh.shardCollection("test.users", {"username" : 1})
	```

### shard key
mongodb 的 sharding 把数据分成了数据块（chunk）来进行管理。在 mongodb sharding 中，chunk 是数据迁移的基本单位。每个节点中的数据都被划分成若干个 chunk 。一个 chunk 本质上是 shard key 的一个**连续区间**。chunk 实际上是一个逻辑划分而非物理划分。sharding 的后端就是普通的 mongod 或者 replica set，并不会因为是 sharding 就对数据做特殊处理。一个 chunk 并不是实际存储的一个页或者一个文件之类，而是仅仅在 config 节点中的元数据中体现。mongodb 的sharding 策略实际上就是一个 range 模式。
shard key应该是一个索引. mongdb会自动根据shard key分布情况进行shard范围调整. 比如年龄起初可被shard为0~17岁和17~80岁. 如果某一范围内数据量很大(比如0~17岁的document数据很多), mongodb shard会对数据多的范围(上述的0~17岁)进行再次分区. 不同sharding范围不能重叠. 比如不能分区为0~18和17~80两个范围. 
对数组上建立的索引不能作为shard key, 这是由于数组中每个元素可能对应到不同的shard 空间(*chunk*)上. 

### shard range
shard 范围的规则是: **`lowBound<=range<highBound`**
shard chunk信息存储在config.chunks集合中. 

### Balancer
随着数据的增长，其中的数据大小超过了配置的 chunk size，默认是 64M 则这个 chunk 就会分裂成两个。因为 chunk 是逻辑单元，所以分裂操作只涉及到元数据的操作。数据的增长会让 chunk 分裂得越来越多。这时候，各个 shard 上的 chunk 数量就会不平衡。这时候，mongos 中的一个组件 balancer 就会执行自动平衡。把 chunk 从 chunk 数量最多的 shard 节点挪动到数量最少的节点。

![sharding balancer](attachment/img/8/sharding-balancer.png)

最后，各个 shard 节点上的 chunk 数量就会趋于平衡。当然，balance 不一定会使数据完全平均，因为移动数据本身有一定成本，同时为了避免极端情况下早晨数据来回迁移，只有在两个 shard 的 chunk 数量之差达到一定阈值时才会进行。默认阈值是 8 个。也就是说，默认情况下，只有当两个节点的数据量差异达到 64M * 8 == 256M 的时候才会进行。这样就不用对刚建好的 sharding ，插入了不少数据，为什么还是都在一个节点里感到奇怪了。那只是因为数据还不够多到需要迁移而已。

在数据迁移的过程中，仍然可以进行数据读写，并不会因此而影响可用性。那么 mongodb 是怎么做到的呢？在数据迁移过程中，数据读写操作首先在源数据节点中进行。待迁移完毕后，再将这期间的更新操作同步到新节点中去。最后再更新 config 节点，标记数据已经在新的地方，完成迁移。只有在最后同步迁移期间的操作的时候，需要锁定数据更新。这样就将锁定时间尽可能缩小，大大降低数据迁移对服务的影响

mongodb 的 sharding 和传统 sharding 的最大区别就在于引入了元数据。看似增加了复杂度，并增加了一些额外的存储，但是由此带来的灵活性却是显而易见的。传统的 sharding 本质上是对数据的静态映射，所有那些数据迁移的困难都是由此而来。而引入元数据以后，就变静态映射为动态映射。数据迁移就不再是难事了。从而从根本上解决了问题。另一方面，用元数据实现 chunk 则降低了实现难度，后端节点仍然可以使用原有的技术。同时，因为不需要对后端数据进行变动，也使部署迁移变得更容易，只需要另外加上 mongos 节点和 config 节点即可。

### shard key选择
通过情况下, 有三种key作为shard key:
- assending key: 
	这种情况下, key在shard server中的分布类似于下图情况:
	![assending key](attachment/img/8/sharding-assending-key.png)
	所有新插入的数据都放到了最后的chunk上,对于shard balancer需要不停的调整, 这种方案并不好.
- random key:
	这种情况下, key在shard server中的分布类似于下图情况:
	![random key](attachment/img/8/sharding-random-key.png)
	数据会在每个chunk中随机均匀的分布. 这是种比较好的方案. 唯一不好的地方在于对数据的随机访问不是很有效(mongs需要访问所有的chunk)
- location-based key:
	location-based并不指要按照地理位置来划分, 指的是优先范围内的划分. 比如年龄, 等级等等.key在shard server中的分布类似于下图情况:
	![location-based key](attachment/img/8/sharding-location-based-key.png)
	我们可以给shard打标签,并指明标签对应的key范围
	```
	sh.addShardTag("shard0000", "USPS")
	sh.addShardTag("shard0001", "Apple")
	sh.addShardTag("shard0002", "Apple")

	sh.addTagRange("test.ips", {"ip" : "056.000.000.000"},{"ip" : "057.000.000.000"}, "USPS")

	sh.addTagRange("test.ips", {"ip" : "017.000.000.000"},{"ip" : "018.000.000.000"}, "Apple")
	```

### shard key 策略
- hashed shard key: 这种shard key对数据检索很快.但对于范围数据检索不利.
	用法:
	```
	db.users.ensureIndex({"username" : "hashed"})
	sh.shardCollection("app.users", {"username" : "hashed"})
	```
	如果在不存在的collection上创建这种key, shard分区会立即创建很多chunks,数据(document)将会被均匀的插入到不同的chunk. 
	但: unique属性, array元素不能用来创建这种shard key. 另外, 需要注意的是浮点数在hash前会进行取整操作, 也就是说, 1和1.9的hash值一样, 会被分配到同一个chunk中. 
- GridFS hashed shard key: GridFS本身会将大文件在collections中分成小文件(注意, GridFS chunk和Sharding chunk不是同一个概念). 这种情况下, 使用files_id作为 hash sharding key会比较好
- firehorse 策略: 有时候, 我们的分区服务器配置也不一样. 比如10个分区中, 有一个是SSD分区, 另外9个是普通Spinning分区. 这种情况下, 我们希望新增数据都放入到SSD分区的chunk中, 再有shard中balancer后续慢慢讲SSD中的chunk移出到其他磁盘分区中. 我们可以这么做:
```
sh.addShardTag("shard-name", "ssd") #给SSD分区打标签
sh.addTagRange("dbName.collName", {"_id" : ObjectId()},{"_id" : MaxKey}, "ssd") #通过_id作为assending key,这样新增数据都会放入ssd分区中.
```
- Multi-Hotspot: 这种情况下, shard key采用compound index. 其中第一个index为固定有限值范围的随机value,第二个index为assending value

### shard key规则
shard key使用index, 但有些限制:
- array 字段不能作为shard key, geospatial index不能作为shard key
- shard key一旦设置, 不能修改. 除非删除所有document, 修改key,再重新插入document

shard key的变化范围(*Cardinality*)不能太低, 比如日志等级logLevel(只有DEBUG,INFO, WARNING,ERROR等有限的几个等级),否则数据都集中在几个chunk中不能分割. 如果要使用这种字段作为shard key, 应该创建compound key. 比如第一个index为logLevel, 第二个index为timestamp

手动sharding: 我们可以连接到mongos上,通过如下命令:
```
db.settings.update({"_id" : "balancer"}, {"enabled" : false}, true)
```
关闭自动balancer,进行手动shard调整: 通过命令:
```
db.chunks.find()
```
找到chunk所在位置, 并通过诸如:
```
sh.moveChunk("test.manual.stuff" /*collection名称*/,{user_id: NumberLong("-1844674407370955160")} /*chunk调整的lowbound值*/, "test-rs1" /*目标分区*/)
```
进行手动调整

### shard管理
- 查看分区状态: sh.status([true]), 这条命令实际上是从config server的config数据库中获取数据
- config server上config db构成:
	- config.shards: 分区信息
	- config.databases: 显示分区集群上的数据库信息
	- config.collections: 显示分区集合信息, 未分区的集合不显示
	- config.chunks: 显示集合分区为逻辑块(*chunk*)的信息
	- config.changelog: 显示分区集群中进行分割,合并定操作的信息
	- config.tags: 显示分区tag信息
	- config.settings: 显示当前的balancer设置和chunk大小
- 查看网络连接
	- 获取连接状态: 在mongos实例上运行 `db.adminCommand({"connPoolStats" : 1})`
	- 限制网络连接
- server管理
	- 添加server
	- 变换集群中的shard
	- 删除shard: `db.adminCommand({"removeShard" : "test-rs3"})`
	- 修改config server
- balancer管理
	- 关闭balancer: sh.setBalancerState(false)
	- 修改chunk大小: chunk大小在config server的config.settings数据库上, `db.settings.save({"_id" : "chunksize", "value" : 32})`
	- 移动chunk: 比如: `sh.moveChunk("test.users", {"user_id" : NumberLong("1844674407370955160")},"spock")`, 会将test.users collection user_id上大于等于1844674407370955160的数据移到spock shard上

### 参考文档
[mongodb-sharding-机制分析](http://xiezhenye.com/2012/12/mongodb-sharding-%E6%9C%BA%E5%88%B6%E5%88%86%E6%9E%90.html  "mongodb-sharding-机制分析")