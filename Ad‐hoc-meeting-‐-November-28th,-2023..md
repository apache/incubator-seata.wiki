# Operator

本次会议主题是 Seata operator 的现有功能演示和讨论。

## TODO

> 有挂载目录的 server raft 集群直接扩缩副本不可行，原有集群无法识别新加进来的节点

**解决方案**：需要先向原有集群调用 `/metadata/v1/changeCluster` 接口更改集群列表

> 目前用户想对 server 进行配置，只能在 CR 的 Env 字段中传入字面量，没有 ConfigMap 和 Secret 的支持

**解决方案**：属于后续可以迭代的功能点

> operator 开发框架的选型，Go vs Java

**解决方案**：还是邮件组发个投票

> 群里讨论的创建期先创建的 Pod 访问不到后创建的 Pod

**解决方案**：不需特别适配，jraft 在访问不到的时候会打印 warning，等到后面的 Pod 创建好了会恢复正常。
可以做的功能：启动集群的时候，找不到节点进行 fast fail，这里是 seata-server 一个可做的功能点。

> 现有代码不知道怎么跑

**解决方案**：需要在 Readme 中再整理一下
