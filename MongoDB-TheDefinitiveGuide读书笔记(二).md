##CRUD

### create
- 普通添加: db.<collectionname>.insert()
- 批次添加: db.<collectionname>.batchInsert()
  使用批次插入需要注意:
	- 批次数据量不能大于48M
	- 批次操作过程中如果抛出异常. 则默认情况下异常之前的操作全部成功,异常之后的操作全部不执行(*即不存在事务的概念*).也可以通过添加continueOnError参数告知忽略异常,继续执行

mongodb在执行添加操作时会进行检查,主要是判断document不能大于16M

### remove
```
db.<collectionName>.remove([params])
```

remove不带参数会将collection中的所有document删除, 但不会删除collection. 如果要删除collection,使用drop()方法.

drop()方法数据删除会被remove()方法块很多.

### update
update操作是原子的
```
db.<collectionName>.update([queryParams],[newValue])
```	

使用update modifier:
- $inc/$dec: number类型内容变更(修改的情况)或添加number类型字段. 注意: 只能使用在number类型的字段, 且不能像某些语言,自动进行类型转换(*type cast*)
- $set: 修改或添加. 注意$set可改变数据类型
- $unset: 删除
- $push: 用于数组元素添加
	```
	db.blog.update({
	  title: 'A blog post'
	}, {
	  $push: {
	    comments: {
	      name: 'jie',
	      content: 'nice post!'
	    }
	  }
	});
	```
- $each: 用于数组元素遍历
	```
	db.stock.ticker.update({"_id" : "GOOG"},
	{"$push" : {"hourly" : {"$each" : [562.776, 562.790, 559.123]}}})
	```
- $slice: 用于数组元素切割
- $sort: 排序: -1表示降序;1表示升序
- $ne: 不等于
- $addToSet: 不重复元素添加到数组中
- $pop: 从数组头尾删除元素. {"$pop" : {"key" : 1}}从数组尾删除元素; {"$pop" : {"key" : -1}}从数组头删除元素
- $pull: 删除数组中符合条件的元素. 注意: 所有匹配的元素都会被删除

"$"可单独使用,表示匹配查询条件数据的位置

### 执行效率
一些modifier的执行效率会比另一些modifier高, 比如$inc一般比$set高.数组操作的modifier一般会比较慢.


### upsert
upsert实际上提供了一个原子操作.如果查询不存在,则执行insert操作;否则执行update操作. 
update()方法的第三个参数即为upsert标识.设置为true,表示进行upsert操作

### save
功能同upsert,进行的是"_id"判断.

### update多个document
默认情况下, update之后更新第一个匹配的document.如果要更新所有匹配的document,将update()方法的第四个参数设置为true

### findAndModify
有时候,我们会先查询出匹配的数据再进行修改. 但这个操作不是个原子操作. 这种情况下,我们可以通过findAndModify使其变成原子的.
```
db.runCommand({"findAndModify" : "processes",
	"query" : {"status" : "READY"},
	"sort" : {"priority" : -1},
	"update" : {"$set" : {"status" : "RUNNING"}})
```

此命令包含如下参数:
- findAndModify: collection名称
- query: 匹配条件
- sort: 排序字段
- update: 更新字段
- remove: 删除document.不能和update同时出现
- new: boolean值.返回更新后的document还是更新前的document
- fields: 只返回document中指定的字段
- upsert: 是否upsert

### write concern
write concern是个客户端的设置,用于告知数据写入后是否要返回ack给client.默认为需要server ack给client.
不管何种write concern,均可以通过db.getLastError()来判断上个命令执行是否成功

### query
格式: `db.<collectionName>.find([queryParam])`
默认多条件查询是AND关系

#### 只查询返回某些字段
可通过find()的第二个参数指定返回字段. 比如:
```
db.users.find({}, {"username" : 1, "email" : 1})
```
1表示返回,0表示不返回. 上述例子中,"_id"也会返回,可通过明确说明{"_id":0}不返回id

#### query criteria
- $lt/$lte/$gt/$gte/$ne: 小于/小于等于/大于/大于等于/不等于
- $in: 数组元素匹配
- $or/$and/$not/$nor: 或/与/非/异或

#### 正则
格式: `/<正则表达式>/<属性>`

#### 数组查询
- $all: 查询条件数组中所有元素均匹配
- $size
- $slice

#### 数组和范围查询
看下面的例子:
```
db.test.find({"x" : {"$gt" : 10, "$lt" : 20}})
```
结果可能会返回{"x" : [5, 25]}. 这是由于范围查询会对数组中的每个元素进行匹配查询. 数组元素25大于10,而5小于20. 为避免这种情况出现,可使用$eleMatch
```
db.test.find({"x":{"$eleMatch":{"$gt":10,"$lt":20}}})
```

#### $where 查询语句
对于复杂的查询条件, 可以通过$where组装js语句来实现
如非必要, 请不要使用这种查询方式. 此种方式比正则查询还慢, 它需要将BSON数据结构转换为JS对象,执行$where中的js语句 

#### 游标(cursor)
- limit
- skip
- sort

#### database command
除了通过shell helper命令(比如:db.test.drop())外, 还可以通过db.runCommand()命令来执行(比如: db.runCommand({"drop":"test"}))

所有的database command命令都可以通过db.listCommands()命令来查看

有些命令需要管理权限, 并且运行在admin数据库中, 这时候应使用adminCommand()命令, 而不是runCommand()命令