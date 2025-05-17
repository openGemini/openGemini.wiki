### data.memtable

##### shard-mutable-size-limit
- 常规模式下，数据在写入store节点时，会在内存中积攒一定量或一定时长，才会刷盘生成TSPP数据文件（由WAL保证可靠性）
- 该参数用于控制内存中数据量，在内存中的数据量 >= 配置值时进行刷盘
- 由于内存中的数据是按[Record](https://github.com/openGemini/openGemini/wiki/Record-%E7%BB%93%E6%9E%84%E8%AF%A6%E8%A7%A3)结构化存储的，实际消耗的内存可能是配置项的2-3倍
- 正在写入数据的内存表叫 activeTable，达到刷盘条件时切换为 snapshotTable，并重新分配一个 activeTable 用于接收新的数据写入，snapshotTable 转入后台协程执行刷盘操作
- 每个shard，只允许有一个 activeTable 和一个 snapshotTable。在刷盘比较慢，数据写入量比较大时，snapshotTable 尚未完成刷盘操作，activeTable 又达到了刷盘阈值，此时可能触发流控。


##### node-mutable-size-limit
- `shard-mutable-size-limit` 是针对单个 shard 的配置
- 数据可能往相同 db rp 的多个shard 写入；也可能往不同 db rp 下的多个shard写入
- 该参数用于控制节点上所有 shard 内存数据量，一般配置为 `N*shard-mutable-size-limit` N >= 2
- 若节点上有M个shard同时写入数据，在 `M*shard-mutable-size-limit > node-mutable-size-limit` 时可能触发流控