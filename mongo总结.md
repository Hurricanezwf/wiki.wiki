### 调优
* 可以通过执行计划分析mongo语句，语法例如：db.collection.explain().find({})。

* 使用混合索引时，不同的使用顺序有不同的查询性能。可以使用hint()手动指定使用哪种索引然后查看执行计划进行比较，详情参照文档：https://docs.mongodb.com/manual/tutorial/analyze-query-plan/

* 加快mongo查询的方式： \
（1）建立索引（每个索引约消耗8KB的存储空间） \
（2）限制返回数量，limit(n) \
（3）在应用层只选择需要的字段返回。这样还能减轻反序列化的压力，降低CPU使用率。 