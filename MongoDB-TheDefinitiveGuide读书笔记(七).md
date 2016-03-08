## Replication
数据写入到master中, 如果要从slave读取数据, 必须要设置slave节点的连接的slaveOk=true(注意: slaveOk是设置在slave connection上, 不是slave 数据库上), 这是由于master向slave同步数据的时候会出现时延.因此默认情况下mongodb是不允许从slave节点读取数据的.

client不能向slave写入数据, 只能master向slave写入数据

### 配置
1. 配置mongod启动配置文件mongd.conf(文件名可随意). 配置内容举例:

	```
	dbpath=/data/db/rs/data1   #数据存放目录
	logpath=/data/db/rs/logs/mongod1.log  #日志文件目录
	pidfilepath=/data/db/rs/mongod1.pid  #pid端口文件
	
	port=4001   #mongodb端口
	
	logappend=true   #追加方式写日志文件
	fork=true        #后台运行
	journal=true     #启用日志选项，MongoDB的数据操作将会写入到journal文件夹的文件里
	oplogSize=2048   #同步操作记录文件大小(MB)
	smallfiles=true  #使用较小的默认文件
	
	replSet=dbset    #副本集名称，同一个副本集，名称必须一致
	```
2. 根据配置文件内容, 创建dbpath,logpath等路径
3. 运行命令 `mongd -f ../rs/mongod.conf `, 启动3个server实例
4. mongo登录其中一个mongod server实例, 配置复制配置

	```
	config = {
	    "_id" : "dbset",
	    "members" : [
	        {"_id" : 0, "host" : "localhost:4001"},
	        {"_id" : 1, "host" : "localhost:4002"},
	        {"_id" : 2, "host" : "localhost:4003"}
	    ]
	}
	```
5. 运行 `rs.initiate(config)` 或 `db.adminCommand({"replSetInitiate" : config})`,初始化repli集群配置

### 动态修改Repli-set配置
- rs.add(): 动态添加
- rs.remove(): 动态删除
- rs.config(): 查看当前配置情况
- rs.reconfig(): 重配集群

### 集群设计
复制集群节点数一般设置为奇数个,这是由于在primary选举时需要超过集群节点数目的半数参与才能进行(防止脑裂问题)

### primary选举流程
当一个secondary节点不能访问primary时, 其就会给其他secondary节点发起选举流程, 要求自己被选举为primary. 其他secondary节点会进行校验: 比如是否也不能连接primary节点, 请求选举节点的同步数据是不是最新的等等. 只有大多数secondary节点都同意发起请求的secondary节点可以成为primary节点,发起请求的secondary节点才能变成primary节点.否则, primary节点选举会继续, 一般来说, 拥有最新数据的节点最可能成为primary节点. **只要有一个节点否决了这个请求,则发起请求的节点还是secondary节点, 选举终止**



### 其他配置属性
- arbiter: 用于复制集群中节点数目为偶数的情况. arbiter节点没有数据,只用于选举,是个很轻量的节点. 通过 `rs.addArb()` 或配置 `"arbiterOnly" : true`属性添加
	arbiter节点配置后, 不能再变成普通节点. 同样, 普通节点不能配置为arbiter节点
	集群中arbiter节点只需要有一个就可以了
- priority: 变成primary节点的优先级. 范围 0~100. 优先级越高,可能性越大. 0表示永远不可能成为primary节点. 对于已存在的集群节点不能配置优先级为0
- hidden: hidden节点不允许client访问. 因此hidden节点也不能成为primary节点(*priority属性要设置为0*)
- slaveDelay: secondary节点在delay多长时间后才同步primary节点. 这个属性主要是预防在primary节点做了不当的操作会立刻影响到secondary节点. 配置slaveDelay要求配置priority为0
- buildIndexes: secondary节点如果只做数据备份,并不被client访问的情况下, collection可以不建立index(设置buildIndexes属性为false). buildIndex是全局有效的, 因此如果想从non-index转变为index,只能删除全部数据, 重新同步. 配置buildIndexes要求配置priority为0

### 数据同步
复制集群中是通过oplog来进行数据同步的. 每个secondary节点都有个同步源来进行同步
![oplog数据同步](attachment/img/7/oplog-sync.png)

#### 初始同步(*initial sync*)
当一个节点进行数据初始同步(*initial sync*)时, 流程如下:
1. 确定同步数据源. 创建local.me collection,删除已存的数据库
2. 同同步数据源进行数据复制
3. 由于复制过程中会产生新的数据(比如在同步数据源中进行了数据更新操作),因此部分document进行再次数据复制
4. 数据再次复制过程中也可能产生新数据, 因此在进行一次
5. 进行索引创建
6. 确认此节点还不能变成secondary节点
7. initial sync过程结束, 此节点可变成secondary节点

#### 处理staleness
如果一个secondary节点拉下数据源节点很多操作数据的时候, 此节点称之为staleness节点. staleness节点会尝试轮流从集群中的其他节点来启动同步过程(有些节点oplog可能也没有完全同步, 但比staleness 节点的oplog日志更新). 如果不能找到这种节点, staleness节点就会停止工作,并且需要完全的重新同步. 
预防出现staleness节点的手段就是要求oplog足够大.

#### 心跳
复制集群中的节点每隔两秒钟会发出心跳请求, 来检查节点状态. 节点状态包括:
- PRIMARY: 主节点
- SECONDARY: 从节点
- STARTUP: 节点启动, 但还没有通过rs配置加入到集群中
- STARTUP2: 初始同步阶段
- RECOVERING: 节点功能正常,但不能读
- ARBITER: arbiter节点的状态
- DOWN: 节点可能启动,但访问不了(比如网络原因)
- UNKNOWN: 区别于DOWN在于,UNKNOWN表示节点一直不能被访问
- REMOVED: 节点从集群中删除
- ROLLBACK: 节点在回滚数据
- FATAL: 节点成员已经放弃尝试功能恢复. 集群不可用

#### RollBack
当primary节点写入了数据, 但还没有同步到secondary节点时就宕机了, 一段时间后如果恢复了, 这时primary节点成为secondary节点,之前写入的数据就需要回滚. 
当需要回滚的数据量超过30M或时间超过30分钟, 回滚就会失败(这可能是由于变成primary节点之前的secondary节点拉下primary节点太多数据造成). 这种情况下需要重新同步数据. 

#### 等待replication write
client对于复制集群的操作同单个server操作没有什么区别. 有个参数需要注意: w. 表示primary将数据复制到多少secondary之后,才返回响应. 一般情况下, 这个值设置为"majority",表示大多数节点复制完成后返回响应,这是种安全的方案. 

### 管理工具
通过rs.initiate()来建立repli-set, rs.add(),rs.remove(), rs.reconfig()

通过rs.reconfig(config, {"force" : true})强制进行重新配置

rs.stepDown(): 将primary降级为secondary

rs.freeze(<秒数>): 当参数>0, 则在这段时间内防止进行选举活动; 当参数=0, 关闭冻结

maintenance 模式: 使节点进入RECOVERING状态(不能进行读操作).
```
db.adminCommand({"replSetMaintenanceMode" : false});
``` 

rs.status(): 查看集群状态

默认情况下, 集群中新加入的节点会从同一个数据中心寻找数据源来进行数据通过, 可以通过rs.syncFrom()或secondary.adminCommand({"replSetSyncFrom" : "ip:port"})来变化同步源

避免复制环: 复制环是指比如A依赖B,B依赖C,C又依赖A. 这种情况下,不可能在同步新的操作数据,应该需要避免.

禁用链式依赖: 默认情况下,集群节点中的secondary节点也可以作为其他secondary节点的数据源, 这可以通过将"allowChaining" 设置为false,其所有secondary节点只能以primary节点作为数据源

通过db.printReplicationInfo()查看primary 节点的oplog信息,通过db.printSlaveReplicationInfo()查看secondary节点的oplog信息

增大oplog文件大小: 这个步骤比较复杂

从一个延迟secondary节点恢复数据

secondary节点建立索引

master-slave方式的备份方式(这个不太常见)



