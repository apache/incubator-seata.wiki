|     pr  | status | description|
| ----------- | ----------- | ----------- | 
| https://github.com/seata/seata/pull/573 | close | 1. 代码存在冲突,并且提交分支还为develop <br> 2. 时间太过久远 <br> 3. 功能具有意义，后续可考虑利用，主要是支持spring-schema |
| https://github.com/seata/seata/pull/860   |   close |1. 将changestatus纳入到状态机中管理，对于后续维护代码有一定帮助，后续可考虑重新利用起来 |
| https://github.com/seata/seata/pull/986   |   close |1. 代码大量冲突 <br>2. 时间太过久远 <br>3. GlobalLockTemplate#execute和TransactionalTemplate大量方法改为static方法，对于hook会尝试共用的问题 |
| https://github.com/seata/seata/pull/1112   |   close |1. 代码大量冲突 <br> 2. 时间太过久远<br>3. k8s的sdk用的是三方的 <br>4. 没有watch的功能，只有不断的刷pod节点列表 |
| https://github.com/seata/seata/pull/1315   |   close |1. 用aspectj构建runnable和Callbale传递xid到其他线程中 |
| https://github.com/seata/seata/pull/1390   |   close |1. 重复pr，乐观锁更新事务数据，已被明华先前的pr解决 |
| https://github.com/seata/seata/pull/1640   |   close |1. 引入oracle的driver，不可接受，其余就是增加oracle的表构建sql，已经有了 |
| https://github.com/seata/seata/pull/1681   |   close |1. saga注解化 目前不需要跟进了,已有新pr替代 |
| https://github.com/seata/seata/pull/1807   |   close |1. channel context没有释放，oom问题修复，涉及重构 |
| https://github.com/seata/seata/pull/2343   |   close |1. 自定义序列化器的配置 |
| https://github.com/seata/seata/pull/2433   |   close |1. 配置名有多个.时无法正确读取，记忆里现在已经没这个问题， 不需要看 |
| https://github.com/seata/seata/pull/2675   |   close |1. 用阿里的ttl最线程间xid传递 |
| https://github.com/seata/seata/pull/2766   |   close |1. ScheduledThreadPoolExecutor改成了HashedWheelTimer，没啥用，作者也没啥说明，也没有回复 |
| https://github.com/seata/seata/pull/2923   |   close |1. 独立encode，decode线程池 |
| https://github.com/seata/seata/pull/2958   |   close |1. e2e测试集成，但是很简单，感觉不需要后续跟进 |
| https://github.com/seata/seata/pull/3091   |   close |1. 由于自动更新列存在，导致有一些时间戳对不上回滚失败，作者增加配置来忽略这些自动更新列的镜像查询 |
| https://github.com/seata/seata/pull/3203   |   close |1. 列入2.1发版计划，目前基于develop开发，需要改分支 <br>2. license为mit，apache可接受 |
| https://github.com/seata/seata/pull/3292   |   close |1. oracle 批量更新和插入，有利用价值，后续可考虑维护起来 |
| https://github.com/seata/seata/pull/3219   |   close |1. 支持读已提交隔离级别设置 |
| https://github.com/seata/seata/pull/3499   |   close |1. 支持指定时间延迟删除globalsession，待商讨 |
| https://github.com/seata/seata/pull/3644   |   close |1. 更精确的对比前后镜像，但是没看出来哪里精确了，作者说有问题在改一下就再也没改过 |
| https://github.com/seata/seata/pull/3943   |   close |1. es的存储模式支持，后续需要的是离线的轨迹分析 |
| https://github.com/seata/seata/pull/3945   |   close |1. antlr oracle的支持 |
| https://github.com/seata/seata/pull/3948   |   close |1. tcc二阶段异步下发 |
| https://github.com/seata/seata/pull/3974  |   open|1. rocketmq支持，纳入到2.1发版中,但是作者已经联系不上,预计社区自行完成 |
| https://github.com/seata/seata/pull/4052   |   open|1. 纳入到2.x backlog中，黑名单支持 |
| https://github.com/seata/seata/pull/4053   |   close |1. 限流支持，2.xbacklog |