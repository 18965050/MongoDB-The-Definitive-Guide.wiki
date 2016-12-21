## 应用监管
- 查看当前操作: `db.currentOp([params])`. 此命令用于查看有问题的操作, 便于后续命令的执行
- 停止当前操作: `db.killOp(operId)`. 这个命令需要预防两种情况:
	- 不要误停止一些系统操作, 比如日志记录,主从复制等等
	- 避免虚幻的操作. 比如批量更新数据库, 但使用的是non-ack的形式(w:0). 这种情况下停止一个update操作后,会发现有更多的update操作在运行(由于是批次操作)

- 使用system profiler: 有一个system.profile collection用于记录每个操作的花费时间. 默认情况下是关闭的(即此collection不会记录东东), 我们可以打开进行系统运行分析(注意: 谨慎使用此功能, 毕竟对mongodb运行性能影响很大,这是由于读和写数据都会使用写锁,用于往system.profile写入数据).
	```
	db.setProfilingLevel(2)   #2表示读和写都会被记录. 
	db.setProfilingLevel(1, 500)	#1表示只有慢操作才会被记录
	db.setProfilingLevel(0)    #关闭profile

	db.getProfilingLevel()   #查看profile信息
	```
	如果打开profile,但system.profile collection不存在,则mongodb会创建一个容积很小(只有几兆空间)的capped collection.你可以先关闭profile, drop系统生成的profile collection, 重新创建一个空间更大的system.profile,再打开profile

- 计算大小: 
	- 计算document大小: 
	```
	Object.bsonsize(db.users.findOne()) 	#计算id为1的document大小
	
	Object.bsonsize(db.users.find())	#计算所有document的大小
	```
	- 计算collection大小:
	```
	db.users.stats()	# 输出结果中的size
	```
	- 计算数据库大小:
	```
	db.stats()
	```

- 使用mongotop和mongostat
	- mongotop类似于Linux的top命令,显示每个数据库中的collection使用情况
	- mongostat: 显示对mongod实例操作情况

## 数据监管
### 认证
使用 `db.addUser()`命令来创建用户(此命令不仅仅可以创建用户, 还可以改密或设置为只读模式), 使用`db.auth()`命令来进行用户登录, 使用 `db.system.users.remove()`命令来删除用户
```
mongod 	# 以非认证情况下启动mongod

use admin
db.addUser("root", "abcd");  #创建管理员账户root

use test
db.addUser("test_user", "efgh");	#创建普通账户
db.addUser("read_user", "ijkl", true); #创建普通只读账户

mongod --auth # 停止mongod并以认证情况下启动mongod

use test
db.test.find();	#为认证情况下不能查询数据

db.auth("read_user", "ijkl"); 	#以普通只读账户登录
db.test.find();	#可以进行数据查询

db.test.insert({"x" : 2});	#此用户不能插入数据

db.auth("test_user", "efgh");	#以普通账户登录

db.test.insert({"x": 2});	#可进行数据插入
db.test.find();	#可进行数据查询

show dbs	#不能进行系统查询

use admin
db.auth("root", "abcd");	#切换admin用户
show dbs	#可以进行系统查询
```

## 索引操作
对已有document的collection创建索引是非常消耗资源的. 默认情况下索引创建是在前台创建,创建过程中数据库会被锁住, 不能进行任何读写操作.我们可以使用后台创建的方式, 虽然创建的时间会比较长, 但不影响数据读写.另外,后台索引创建还有个好处在于资源消耗比较小,不太会出现由于系统内存不足而删除mongod进程的情况.
```
db.foo.ensureIndex({"someField" : 1}, {"background" : true})
```

### Replica-Set/Shard-Set索引创建
replicaSet集群中,默认情况下, 我们只需要在primary节点上创建索引. 当往secondary节点数据同步时, 索引会自动在secondary节点创建. 但如果索引创建时间很长(比如collection中document数据很多),这种方式会导致secondary节点很长时间不能进行数据读写. 这种情况下, 我们可以这么做:

1. 停掉secondary节点

2. 以standalone方式启动secondary节点

3. 创建索引

4. 加入到replica set中

5. 对其他secondary节点重复上述1~4的操作

shardSet集群同意适用此种方式

### 索引删除
通过如下命令:
```
db.runCommand({"dropIndexes" : "foo", "index" : "alphabet"})	#删除某个index
db.runCommand({"dropIndexes" : "foo", "index" : "*"})	#删除整个collection中的index
```
来删除索引

## 数据压缩
数据压缩是个耗资源的操作, 需要谨慎使用.压缩时, 节点状态会变成RECOVERING状态,不能进行读操作.基本使用如下:
```
db.runCommand({"compact" : "collName"})
```
压缩可以指定padding factor(范围1~4), 默认为1
数据压缩后, 并不能释放mongdb已用的磁盘空间, 只是将数据(document)往前移,留出更多的可用空间

## 移动collection
通过如下命令:
```
db.sourceColl.renameCollection("newName")
```
可以实现collection重命名, 这个命令还有个参数: dropTarget(true表示如果target存在则删除, false表示抛出异常. 默认为false)

通过命令:
```
db.runCommand({"cloneCollection" : "collName", "from" : "hostname:27017"})
```
可实现collection克隆到其他server上.
这样, 结合这两个命令可实现collection的移动

## Durability
### journal
mongodb的journal只是在mongod真正把改动写进数据库文件之前记录这个操作，以防在进程突然中断时数据库文件会损坏,类似于oracle的redo log,用于故障恢复和持久化。

启动journal功能使用mongod --journal选项，也可以关闭--nojournal，在2.0之后的版本，journal都是默认打开的，以确保数据安全。在version < 2.0 或者32位的系统上都是默认关闭的 。因为打开journal会使用更多的内存，而32位系统支持的内存太小，所以关闭了。

由于Mongodb会事先初始化journal空间，而且在初始化完成之前是不会打开监听端口的，所以启动后可能会有一段时间连不上，不用紧张，查看日志，待journal初始化完成之后再连接。这里也建议，尽量使用ext4或者xfs等文件系统，诸如ext3这样的文件系统，初始化磁盘会非常慢，你会看到启动mongod之后，很长一段时间都停留在打印日志的状态，而用ext4会瞬间完成。而且Mongodb在运行时对db的空间也采用预分配的机制，所以使用更高级的文件系统是很有帮助的，防止磁盘引起的高并发下拥堵问题。

journal存放在数据文件的/journal/文件夹下，运行时的文件一般是这样的
![journal files](attachment/img/9/journal-files.png)

其中j.32,j.33是使用中的journal文件，当单个文件达到1GB的时候，就会创建一个新的文件，旧文件不会循环使用，自动删除。lsn保存最后使用的journal序列号，是个2进制文件，跟mysql-bin.index作用差不多。prealloc.2是还未使用的初始化的journal文件。使用db.shutdownServer()和kill -2关闭的系统，也就是clean shutdown，journal文件夹下除prealloc.*文件 都会被删除。       如果系统掉电或者运行时死机，再启动时，mongo就会使用journal进行恢复，不用运行repair。
我们可以将journal，oplog，data做快照备份，在数据丢失的时候，可以恢复到最近的状态，保证安全。

journal除了故障恢复的作用之外，还可以提高批量写入提交（batch-commit）的性能，，journal一般默认100ms刷新一次，在这个过程中，所有的写入都可以一次提交，是单事务的，全部成功或者全部失败。关于刷新时间，它是可以更改的，范围是2-300ms，但是这并不是绝对的。mongodb提供了journal延迟测试的函数:
```
db.runCommand("journalLatencyTest")
```
修改journal提交时间间隔命令为:
```
db.adminCommand({"setParameter" : 1, "journalCommitInterval" : 10})	#将journal commit时间间隔设置为10ms
```
journal在commit的时候会阻塞client的写入.

mongod.lock文件是一个很重要的文件, 特别对于no journal这种情况. 默认情况下, 如果server被正常关闭, 这个文件会被删除. 如果异常关闭server, 此文件不会被删除. 这样再次启动就会启动不了. 千万不要为了能启动server而删除此文件, 这样数据的完整性就不能被保持. 

### collection崩溃检查
通过如下命令:
```
db.collectionName.validate()
```
来检查collection是否崩溃.对于collection中的index检查可通过遍历collection中所有的document来判断. 如果输出有异常,则一般表示有index崩溃.