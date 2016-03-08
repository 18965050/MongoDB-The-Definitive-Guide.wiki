## Aggregation Framework
聚合用于从collection中进行文档的筛选,抽取,分组,排序等活动.

聚合的结果不能写入到collection中,只能返回给client, 因此聚合结果被限制不能大于16M

聚合采用一种类似于Unix管道操作的方式, 前一个操作的输出作为后一个操作的输入.

## Pipeline Operation
- $match: 筛选出匹配的结果. 一般放在管道的最前面
- $project: 用于从document中抽取字段,重命名字段等.注意: 字段重命名后建立在原先字段的索引会失效.
  project过程中可能会使用一些表达式.包括:
	- 数学表达式: 
		- "$add" : [expr1[, expr2, ..., exprN]]
		- "$subtract" : [expr1, expr2]
		- "$multiply" : [expr1[, expr2, ..., exprN]]
		- "$divide" : [expr1, expr2]
		- "$mod" : [expr1, expr2]
	- 日期表达式: "$year", "$month", "$week",
	"$dayOfMonth", "$dayOfWeek", "$dayOfYear", "$hour", "$minute", and "$second".
	- 字符串表达式: 
		- "$substr" : [expr, startOffset, numToReturn]
		- "$concat" : [expr1[, expr2, ..., exprN]]
		- "$toLower" : expr
		- "$toUpper" : expr
	- 逻辑表达式:
		- "$cmp" : [expr1, expr2]
		- "$strcasecmp" : [string1, string2]
		- "$eq"/"$ne"/"$gt"/"$gte"/"$lt"/"$lte" : [expr1, expr2]
		- "$and" : [expr1[, expr2, ..., exprN]]
		- "$or" : [expr1[, expr2, ..., exprN]]
		- "$not" : expr
		- "$cond" : [booleanExpr, trueExpr, falseExpr]
		- "$ifNull" : [expr, replacementExpr]

- $group: 文档分组.分组过程中可能用到一些操作,包括:
	- 数学操作:
		- "$sum" : value
		- "$avg" : value
	- 边界操作:
		- "$max" : expr
		- "$min" : expr
		- "$first" : expr
		- "$last" : expr
	- 数组操作:
		- "$addToSet" : expr
		- "$push" : expr
- $unwind: 将文档中的某一个数组类型字段拆分成多条，每条包含数组中的一个值。
- $sort: pipeline结果排序
- limit: 限制返回的文档数
- skip: 跳过的文档数

## MapReduce
mapreduce是数据聚合的一个重要工具, 它可以简化数据聚合框架中的查询语句. mapreduce分为map和reduce两个阶段(这个概念和hadoop mapreduce一致, 不赘述了)

使用参数:
- mapreduce: 要进行mapreduce的collection名称
- map: map函数
- reduce: reduce函数
- finalize: 对reduce输出结果进行最终处理函数
- keeptemp: 是否保存临时集合. mapreduce过程中会产生临时collection, 默认的命名规则为mr.<collectionName>.<timestamp>.<db-jobid>. 在mapreduct结束时会自动删除. 当设置此值为true, 则不会自动删除, 需要手动删除.
- out: 统计结果存放集合. 设置此值暗示keeptemp为true
- query: map之前的文档过滤
- sort: map之前的排序
- limit: 发送给map的最大数量限制
- scope: 向map、reduce、finalize导入外部变量
- verbose: 显示详细的时间统计信息

## Aggregation Command
mongo shell中提供了一些简单的聚合命令, 包括:
- count: 根据查询条件统计总数
- distinct: 根据指定的key输出不同的value
- group: 用于分组