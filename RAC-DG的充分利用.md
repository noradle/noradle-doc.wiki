# 关于利用 data guard 实现读写分离，分担负载
* nodejs 通过查看 http method 或者代表 methodOverride 的参数判断请求是否只读.

# 利用 RAC 将不同的数据处理分布到不同的节点
* 按照功能分，如按照 url
* 按照数据分区分，如用户的 hash 值等等

