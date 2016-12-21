## Capped Collection
collection的size固定. 如果超出, 最早的document就会被删除
capped collection有一些使用限制:
- 不允许remove/delete操作
- update如果新增document也不被允许
- 不能被分片

capped collection由于document都是顺序插入的, 因此写入的速度很快

capped collection一般用于做日志rollover

```
db.createCollection("my_collection", {"capped" : true, "size" : 100000});		#固定100000长度的字节

db.createCollection("my_collection2",{"capped" : true, "size" : 100000, "max" : 100});	#固定100000长度的字节或最多100个document
```

capped collection创建成功后不能被修改(这里指的是结构), 除非drop并re-create

可以通过如下命令:
```
db.runCommand({"convertToCapped" : "test", "size" : 10000});
```
将当前普通collection变成capped collection

capped collection可使用自然排序, 即document插入的顺序(也就是从最老到最新的顺序)

capped collection可使用tailable cursor(类似于unix *tail -f *命令). 不过mongdb shell不支持tailable cursor

## Time-To-Live Index
TTL Index允许为每一个文档设置一个超时时间, 文档超过这个时间就会被删除.
MongoDB会每分钟扫描下TTL Index,判断是否过期, 因此需要注意此过期粒度.

## Full-Text Index
对于文本字段, mongodb支持创建full-text index.这种index会将文本拆词,解析并创建索引. 因此它的使用成本是非常高的, 创建时速度也很慢. 
使用步骤:

1. mongo启动client时带参数--setParameter textSearch
Enabled=true 或通过 db.adminCommand({"setParameter" : 1, "textSearchEnabled" : true}) 开启使用text index开关

2. 创建索引时索引字段设置"text"值. 比如:
	```
	db.hn.ensureIndex({"title" : "text"})
	```

## Geospatial Index

## 使用GridFS存储文件
GridFS一般用来作为mongodb的大文件存储工具.它会将大文件切割为若干小块(chunk)进行存储.