## 应用设计

### 范式Vs非范式
mongodb由于不能使用join进行多collection查询, 因此在schema设计时需要多考虑使用embed document来替代表关联(这个也是nosql的通用问题). 

一般来说, 多表关联对应数据写入性能比较高(只需要修改某个表的字段数据,其他表数据不变), embed document对于数据查询性能比较高(查询一个document就可以获取所有数据)

![embed document对比reference](attachment/img/6/embeddocument-vs-reference.png)

## 数据操作优化
建立索引一般来说对数据检索速度回比较快, 但对数据写入比较耗时(因为需要生成索引). 因此需要在这方面做平衡.

padding factor也是个需要考虑的因素.padding factor的产生可能是由于开始是我们队document没有预先做规划, 而后期不断往document中添加新的字段(document是没有schema的, 可以动态变更). 而mongodb发现document不断扩展的情况下, 下次再生成新的document时会预留这部分空白内容,使得padding factor不断变大.  mongodb中, padding factor可以通过 `db.<collectionName>.stat()`命令查看. 如果padding factor大于1.2, 就需要考虑手动padding. 方法为在collection最后添加一个garbage字段.

有些数据只会在短时间内有效, 超过这个时间就没有意义了. 这时候我们可以考虑通过capped collection和TTL Index来实现旧数据的清除. 

## 一致性管理

## 何时不使用mongodb
- 不支持事务
- 不支持join进行多表查询
- 第三方Client API支持力度不如关系型数据库