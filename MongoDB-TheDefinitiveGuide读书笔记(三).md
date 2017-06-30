## 索引
格式: `db.<collectionName>.ensureIndex({<fieldName> : 1})`

每个collection最多只能有64个index

复合索引(*compound index*): 类似于关系数据库中的复合索引

当使用复合索引时, 注意复合索引的升降序和实际需求一致. 如果是单个索引, 则没有此要求

hint: 类似于oracle中的hint, 指引mongodb使用相应的索引

如果我们建立了一个复合索引,其隐式的也会创建复合子集索引. 比如如果我们创建一一个复合索引: {"a": 1, "b": 1, "c": 1, ..., "z": 1}, 则相应的复合子集索引{"a": 1},{"a": 1, "b": 1}, {"a": 1, "b": 1, "c": 1}等等都会被创建. 但{"b": 1},{"a": 1, "c": 1}不会被创建(这个和关系型数据库中的复合索引概念一致)

有些操作即便索引被创建,也不会使用. 比如$where, $exists,$nin等. 有些虽然可以使用index, 但效率不一定高, 比如$ne

建立复合索引时注意将精确匹配的字段索引放在前面, 范围匹配的字段索引放在后面

默认情况下, 一个查询只会使用一个索引(单个索引或复合索引),但如果查询语句中有$or, 则可能使用多个索引, 并将结果去重合并. 这种方式效率其实并不高

对embed document(内嵌document)建索引: 这种方式和建立普通索引没有什么区别. 但要注意对embed document建索引和对embed document中的field建立索引是完全不同的.

给数组建索引实际上是给数组中的每个元素建立索引,因此成本很高. 一个collection中只允许有一个数组索引.这个索引又被称为multikey index,可通过explain()输出isMultikey来判断. multikey index不能再变成non-multikey index

explain()输出结果说明:
- cursor: 何种游标类型. 如果是用索引一般显示BtreeCursor
- isMultiKey: 查询是否使用数组索引
- n: 查询返回结果数
- nscannedObjects: 扫描过的document数
- nscanned: 如果cursor为index,表示扫描过的index数; 如果cursor为FullTableScan, 表示扫描过的document数
- scanAndOrder: 是否使用内存排序结果
- indexOnly: 是否为covered index query
- nYields: 查询过程中让出时间片(暂停)给写进程的次数
- millis: 查询总耗时
- indexBounds: 描述被使用的索引

何时不使用索引:
- 查询返回结果很多的情况: 索引查询需要经过两个步骤: 索引检索和通过检索指针查询document, 而全表查询只需要查询document.一般来说, 返回结果占全表结果的30%左右,就需要考虑是否使用索引(这个可以通过explain()评估)

### 索引分类
- 唯一索引(*unique index*): 通过属性 {"unique" : true} 来创建.不要对null字段创建唯一索引
- 复合唯一索引(*compound unique index*)
- 稀疏索引(*sparse index*): 如果一个字段在document中可能存在也可能不存在. 要对此字段存在时建唯一索引,就需要考虑稀疏索引了. 通过属性{"sparse" : true} 来创建

### 索引管理
所有的索引都存放在system.indexes collection中, 不要手动去改此collection中的内容, 通过insureIndex()和dropIndex()来管理索引.
可以通过`db.<collectionName>.getIndexes()`查看某个collection中所有索引