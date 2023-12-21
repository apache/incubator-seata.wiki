# PoalrDB-X
## PolarDB-X 概述
### PolarDB-X 架构演进
当前，分布式数据库领域有3大技术方向：**Sharding技术**，**NewSQL原生分布式技术**，**云原生DB技术**。每种分布式都有其独特的优势和特点。PolarDB-X的架构继承了**DRDS**和**X-DB**技术的稳定性，结合了PolarDB的**云原生**技术，融入了**NewSQL**对于分布式数据一致性的能力，提供新的云原生+分布式的产品。
![image.png](https://cdn.nlark.com/yuque/0/2023/png/29347574/1692332722025-063a7323-d150-4d67-98f2-5849c8e79344.png#averageHue=%23f2eeec&clientId=u772a70ce-ed52-4&from=paste&id=u43234a32&originHeight=667&originWidth=1673&originalType=url&ratio=1.25&rotation=0&showTitle=false&size=364429&status=done&style=none&taskId=ub4ad9db0-0e8e-4b96-ace9-11ec3b7a9f1&title=)

### PolarDB-X 发展历史
![image.png](https://cdn.nlark.com/yuque/0/2023/png/29347574/1692332721338-ab528dfc-bc44-4e4f-949d-39c850938f13.png#averageHue=%23fefdfd&clientId=u772a70ce-ed52-4&from=paste&id=uc074b6a6&originHeight=600&originWidth=1835&originalType=url&ratio=1.25&rotation=0&showTitle=false&size=226138&status=done&style=none&taskId=u0176d815-7d75-4572-9629-de19a844e68&title=)

- 2009年，阿里面临数据资源需求与业务增长之间的鸿沟。为弥补这一差距，提出了“**去IOE**”理念，由此从纵向扩展到横向扩展，由商业软件到开源软件，为云计算铺路。
- **TDDL**阶段，阿里开始实践"去IOE"理念（**key**：阿里内大规模应用；开创分库分表技术）。同年11月，发布了TDDL（Taobao Distributed Data Layer），这是阿里对高并发交易系统的一个开源数据库解决方案。凭借其独特的三层拆分结构，TDDL在2011-2015年间成为阿里的统一接入标准，广泛应用于多个业务领域。
- **DRDS**阶段（**key**：云端商业化；高性能SQL引擎）。2016年，阿里巴巴进一步推动其分布式数据库技术，开发了DRDS（Distributed Relational Database Service）。DRDS不仅持续强化SQL引擎性能，还积极为公有云用户提供服务。这个阶段标志着从中间件向真正的分布式数据库系统迈进。
- 2019年，**PolarDB-X**正式被提出（**key**：架构与品牌升级）。由DRDS转型为**PolarDB-X 1.0**，其不仅继承了DRDS的所有优点，还加入了更多企业级特性，支持以PolarDB MySQL为存储节点，强化了安全性和可靠性。PolarDB-X 1.0支持以PolarDB MySQL作为存储节点，大幅提高集群IO能力以及柔性分布式事务，且面向政企客户需求增强了安全特性，例如，一致性备份恢复、SQL闪回、SQL审计等。
- **PolarDB-X 2.0**阶段（**key**：**透明分布式、开源**）。2.0基于**透明分布式**理念提供了**默认主键拆分策略**、基于TSO和MVCC的高性能强一致分布式事务、基于一致性Hash分区策略的分布式线性扩展能力、全局一致性Binlog和全局一致性备份能力。数据节点(DN)采用阿里自研的基于X-Paxos的三副本强一致MySQL分支，确保在容灾过程中RPO=0。这一版本全面采纳了开源，在全球范围内扩大了服务，并开始为未来探索，包括国产化、HTAP混合负载等多个方向。



## PolarDB-X 核心技术

### 产品架构
1.0（DRDS）和2.0都基于存储计算分离的**Shared-Nothing**架构，最大限度地发挥弹性扩展能力。
#### ① 1.0 架构
![](https://cdn.nlark.com/yuque/0/2023/jpeg/29347574/1692332720350-e7a51cc9-c705-475d-853d-4cce1d4ed853.jpeg#averageHue=%23a6c195&clientId=u772a70ce-ed52-4&from=paste&id=uedd68583&originHeight=915&originWidth=1883&originalType=url&ratio=1.25&rotation=0&showTitle=false&status=done&style=none&taskId=u9e6035d8-69fa-4b2a-8d18-7745f60ee25&title=)
如同大多数传统单机关系型数据库，1.0分为**网络层**、**协议层**、**SQL解析层**、**优化层**和**执行层**，其中优化层包含逻辑优化和物理优化，执行层包含单机两阶段执行、单机并行执行和多机并行执行，应用了多种传统单机数据库优化和执行技术。
#### ② 2.0 架构
![image.png](https://cdn.nlark.com/yuque/0/2023/png/29347574/1692332720477-21aa4a9f-0c5d-40a4-b6b5-16c9fa751735.png#averageHue=%23ee752c&clientId=u772a70ce-ed52-4&from=paste&id=u47c48972&originHeight=854&originWidth=2110&originalType=url&ratio=1.25&rotation=0&showTitle=false&size=227400&status=done&style=none&taskId=ue71ea748-f7c4-4ee0-99c0-95ce80e144f&title=)
**2.0**整个架构核心分为**3部分**：

1. **CN**(全称：Compute Node/计算节点)，主要提供**分布式SQL引擎**，解决分布式事务协调、优化器、执行器等。
2. **DN**(全称：Data Node/存储节点)，主要提供**数据存储引擎**，比如InnoDB和自研存储引擎(X-Engine和神秘列存)，解决数据一致性和持久化，并提供计算下推能力满足分布式要求(比如Project/Filter/Join/Agg等下推计算)，可支持本地盘和共享存储。
3. **GMS**(全称：Global Meta Service/全局元数据服务)，主要提供分布式下**元数据和全局授时服务**，比如TSO、表的metadata信息等。

除此以外，会有专门的接入点(endpoint)的设计，可以理解为基于负载均衡设备提供的vip/dns。一个数据库实例可以有不同策略的节点，比如HTAP endpoint，会基于全局版本号、智能策略分流OLTP和OLAP到不同副本上，满足混合负载下的强一致、强隔离的诉求。
### 核心特性
以下不罗列对比所有调研的1.0 vs 2.0的特性，例如混合负载HTAP、全链路监控和审计等，重点关注适配Seata所关注的两者**架构差异**、**分布式事务实现**、以及**与MySQL的兼容性**。
#### ① 扩展性原理（扩容 & 迁移）
**1.0的拓展性原理？**
对于PolarDB-X 1.0来说，其架构继承了更多DRDS的特性，作为Proxy层，后端由计算层实例与存储层私有定制RDS实例组成，通过**挂载多个MySQL进行分库分表水平拆分**，对应到MySQL的partition上。通过这种将数据分散到多个存储资源MySQL的方式，实现获取数据读写并发和存储容量分散的效果。
**1.0如何迁移和扩容？**
和传统的DRDS拓展一样，1.0具备数据水平拆分的能力，可以将数据库数据按某种规则分散存储到多个MySQL数据库上，对外服务尽可能保证如同单MySQL数据库体验。拆分后，在MySQL上物理存在的数据库称为分库，物理的表称为分表（每个分表数据是完整数据的一部分）。通过增加RDS/PolarDB MySQL实例数，将原有的分库迁移到新的RDS/PolarDB MySQL实例上，达到扩容的目标。
**2.0的拓展性原理？**
而PoalrDB 2.0的拓展方式随着架构演进发生了较大变化，更注重分布式的线性拓展。2.0将数据表以**水平分区**的方式，分布在多个存储节点（**DN**）中。数据分区方式由分区函数决定，支持哈希（Hash）、范围（Range）等常用的分区函数，SQL层将会自动完成查询路由、结果合并等。
**2.0如何迁移和扩容？**
当新的数据节点加入实例时，PolarDB-X将自动触发扩容任务，将数据进行再平衡（Rebalance）。
以下图为例，orders表原本分布在4个数据节点上。用户进行扩容后，实例的数据节点数量从4个增加到6 个，触发PolarDB-X的再平衡任务，将部分数据分区从旧节点移动到新节点上。这一过程在后台利用空闲资源完成，对业务线上流量无影响。
![image.png](https://cdn.nlark.com/yuque/0/2023/png/29347574/1692334307584-1923cb76-a246-4f5f-8558-3c555a1ab0df.png#averageHue=%23f9f9f9&clientId=u772a70ce-ed52-4&from=paste&id=u2f918306&originHeight=516&originWidth=812&originalType=url&ratio=1.25&rotation=0&showTitle=false&size=32682&status=done&style=none&taskId=u7f36ef50-b6ab-416b-80d8-efa61c76892&title=)

- **高可用**

经过阿里多年双11验证的X-DB(**X-Paxos共识协议能力**)，提供数据强一致，保证节点故障切换时 RPO=0。另外支持多样化的部署和容灾能力，比如基于Paxos强同步的同城三机房、三地五中心，另外搭配binlog异步复制的两地三中心、异地灾备、异地多活等。尤其在异地长距离传输上，基于 Batching & Pipelining 进行网络优化来提升性能。

- **高兼容**

PolarDB-X主要兼容MySQL，包括SQL、函数类型等，技术上引入全局时间授时服务，提供**全局一致性的分布式事务能力**，通过**TSO+2PC**提供数据库完整的ACID能力，满足分布式下的Read-Commited/Repeatable-Read的隔离级别。同时在分布式事务的基础上，提供**全局二级索引**能力，通过事务多写保证索引和主表数据强一致的同时，引入基于代价的CBO优化器实现**索引选择**。除此以外，在元数据和生态对接层面，PolarDB-X基于Online DDL的技术提供了分布式下**元数据的一致性**。同时硬件层面，兼容主流国产操作系统和芯片认证，比如麒麟、鲲鹏、海光等。
另外在业界主流的分布式数据库里，分布式下的redolog/binlog等数据库变更日志其实一直被厂商所忽视，从关系数据库的发展历史来看，生态和标准对于市场规模化非常重要，PolarDB-X 2.0会支持全局binlog能力，全面兼容和拥抱MySQL数据库生态，用户可以将PolarDB-X当做一个MySQL库，采用标准的binlog dump协议获取binlog日志。

- **高扩展**

PolarDB-X基于**Share-Nothing**的架构支持水平扩展，同时支持数据库在线扩缩容能力，在OLTP场景下可支持千万级别的并发、以及PB级别的数据存储规模，同样在OLAP场景下，引入MPP并行查询技术，扩展机器后查询能力可线性提升，满足TPC-H等的复杂报表查询诉求。

- **HTAP**

随着移动互联网和Iot设备的普及，数据会产生爆炸式的增长趋势，传统的OLTP和OLAP的解决方案是基于简单的读写分离或者ETL模型，将在线库的数据T+1的方式抽取到数据仓库中进行计算，这种方案存在存储成本高、实时性差、链路和维护成本高。PolarDB-X 2.0设计中支持OLTP和OLAP的混合负载的能力，可以在一个实例里同时运行TPC-C和TPC-H的benchmark测试，保证AP的查询不影响TP流量的稳定性。核心技术层面也有创新性，比如会在计算层精确识别出TP和AP的流量，结合多副本的特性和多副本的一致性读能力，智能将TP和AP路由到不同的副本上，同时在AP链路上默认开启MPP并行查询技术，从而在满足隔离性的基础上，线性提升AP的查询能力。在存储层上，也在完善计算下推能力，未来也会提供高性能列存引擎，实现行列混合的HTAP能力。

- **极致弹性**

PolarDB-X结合PolarDB云原生的技术，可以基于PolarDB的共享存储+RDMA网络优化能力，提供秒级备份、极速弹性、以及存储按需扩展的能力。基于共享存储的基础上，结合分布式的多点写入能力，可以在不迁移数据的前提下提供秒级弹性的能力，给到用户完全不一样的弹性体验。

- **开放生态**

PolarDB-X全面拥抱和坚定MySQL的开源生态，做到代码完全自主可控的同时满足分布式MySQL的兼容性，架构做到简单开放，只要具备一定MySQL背景的同学即可完成持续运维。除此以外，PolarDB-X和阿里云的数据库生态有完整的闭环对接，支持如DTS/DBS/DMS等，可打通阿里云的的整个大生态。
#### ② 分布式事务实现
1.0，针对MySQL **5.6**版本用户，或PolarDB-X 1.0版本低于5.3.4：对于MySQL 5.6版本，由于MySQL XA协议实现尚不成熟，PolarDB-X 1.0自主实现了**2PC**事务策略用于分布式事务。
1.0，针对MySQL版本≥**5.7**，并且PolarDB-X 1.0版本≥5.3.4：对于MySQL 5.7及更高版本，PolarDB-X 1.0默认基于**XA事务协议**进行分布式事务。具体地，PolarDB-X 1.0分布式事务使用体验和单机MySQL数据库完全一致，例如：SET AUTOCOMMIT=0开启一个事务；COMMIT提交当前事务；ROLLBACK回滚当前事务。如果事务中的SQL仅涉及单个分片，1.0会将其作为单机事务直接下发给MySQL；如果事务中的SQL语句修改了多个分片的数据，1.0会自动地将当前事务升级为分布式事务。
1.0中的**柔性事务**？区别传统的两阶段提交 (XA) 事务，基于最终一致性原理的 “柔性事务” 能够更好的满足应用的高性能与高可用要求。如果一个事务同时修改多个分库的数据，无法简单保证所有分库一定都能提交成功。如果在事务提交过程中出错，会出现一些分库提交成功、另一些分库失败回滚，产生数据不一致。因而无法保证事务的原子性。而PolarDB-X 1.0柔性事务在涉及多个分库时，将根据SQL语句的含义**自动生成相应的补偿操作**；一旦发生 “一些分库提交成功、另一些分库提交失败” 的情况，PolarDB-X 1.0用记录的**补偿操作撤消之前的修改**，从而保证事务的原子性，实现数据的最终一致。类似Seata AT的做法，重点在于拦截具体的 SQL 语句、存储数据操作前后快照、引入全局锁保证事物间写隔离、自动生成反向补偿 SQL 语句等，但此处的事务维度在于分库分表层，而不是业务层面面向数据源的事务。
2.0如何做到**强一致的分布式事务**？2.0中，架构发生了较大变化，通过引入**中心授时服务（TSO）**，结合**多版本并发控制（MVCC）**，确保读取到一致的快照，而不会读到事务的中间状态。如下图所示，提交事务时，计算节点（CN）执行事务时从TSO获取到时间戳，随着数据一同提交到存储节点（DN）多版本存储引擎上，CN通过读取快照时间戳去DN上读取相应版本的数据。
![image.png](https://cdn.nlark.com/yuque/0/2023/png/29347574/1692353463305-99d184f5-d3f9-49d3-8a60-f38e2bdc1482.png#averageHue=%23e9bd9b&clientId=u772a70ce-ed52-4&from=paste&id=u7fd94018&originHeight=1124&originWidth=2768&originalType=url&ratio=1.25&rotation=0&showTitle=false&size=1011544&status=done&style=none&taskId=u6204a255-4800-4333-a3fb-c7727721863&title=)
2.0的TSO中心授时PolarDB-X分布式事务支持MVCC多版本，分布式的版本号依赖于中心授时服务来生成全局单调递增的时间戳，基于中心授时为版本提供事务的一致性读取。PolarDB-X元数据服务（GMS）基于Paxos共识协议提供一个具备三节点高可用性的服务，PolarDB-X的计算节点（CN）会通过RPC接口和元数据服务（GMS）进行通讯并获取中心授时。
2.0的事务2PC提交以转账场景为例，假设用户账户是一张分区表，那么同一笔转账交易的转入方和转出方很可能位于不同的数据节点上，因此需要分布式事务来保证转账结果正确。
```sql
BEGIN;
UPDATE account SET balance = balance - 20 WHERE name = 'Alice';
UPDATE account SET balance = balance + 20 WHERE name = 'Bob';
COMMIT;
```
如果事务内写入的数据涉及多个分区，2.0的计算节点将会使用**2PC**提交事务，即便在事务提交过程中发生节点宕机等问题，基于2PC的事务恢复机制也能确保事务原子性。
2.0的MVCC多版本（如何快照读？）以上面的转账场景为例，如何在转账的同时查询所有账户的余额总额（“对账”）：
```sql
SELECT SUM(balance) FROM account;
```
因查询操作的数据涉及多个分区，2.0首先会获取中心授时确定读取版本，读取过程中会对每行数据的**MVCC多版本**进行可见性判断，确保只会读取在**全局时间戳**之前已完成提交的事务。
例如转账事务在多个数据节点的提交有先后时间差，已提交的分支事务因为数据版本号不满足可见性，正在提交的事务数据全部不可见，从而确保总额数据读取的一致性。

#### ③ MySQL生态兼容
**1.0中：相对2.0，存在部分兼容性问题，官网称支持90%MySQL语法**
1.0不兼容的部分语法都有哪些？参见[SQL使用限制](https://help.aliyun.com/zh/polardb/polardb-for-xscale/sql-limits?spm=a2c4g.11186623.0.0.5a123d7eQKYNP7#multiTask1408)
1.0是否支持让SQL在指定的分库上执行？参见[指定分库执行SQL](https://help.aliyun.com/document_detail/71287.html)
1.0中对分表键做UPDATE操作时会报错？是否支持对拆分键字段的值进行修改？1.0实例从V5.4.7-16000638版本开始支持UPDATE更新逻辑表的拆分键字段。因此，若在对分表键做UPDATE操作时出现报错的情况，先[**查看实例版本**](https://help.aliyun.com/zh/polardb/polardb-for-xscale/overview-18#section-hdz-o83-jil)是否大于或等于V5.4.7-16000638，否则建议[**升级版本**](https://help.aliyun.com/zh/polardb/polardb-for-xscale/user-guide/upgrade-the-version#multiTask412)至V5.4.7-16000638及以上后，再尝试UPDATE操作
1.0支持MySQL的存储过程、跨库外键和级联删除等高级特性吗？1.0不支持存储过程、跨库外键和级联删除。如果需要自定义函数，请尝试通过组合MySQL标准函数解决。参见[**SQL使用限制**](https://help.aliyun.com/zh/polardb/polardb-for-xscale/sql-limits#multiTask1408)
......
**2.0中：官网称100%兼容MySQL生态**
**MySQL协议**
PolarDB-X通讯协议兼容MySQL协议，可以使用常见的驱动直接连接到PolarDB-X实例，包括JDBC Driver、ODBC Driver、Golang Driver等，并且兼容MySQL SSL、Prepare、Load等传输协议。
**SQL兼容性**
PolarDB-X 2.0兼容MySQL的各种DML、DAL、DDL语法，其中包括：

- 兼容绝大部分MySQL函数（包括JSON函数、加密解密函数等）。
- 兼容MySQL 8.0的视图、CTE、窗口函数、分析函数等。
- 支持MySQL的各种数据类型，包括类型精度的支持（比如时间戳、Decimal类型）。
- 兼容常见的MySQL字符串Charset及Collation。
- 兼容绝大部分information_schema视图。

**ACID事务**
PolarDB-X 2.0 事务采用基于乐观读（ReadView）、悲观锁的设计，支持ANSI标准中的四种隔离级别，且行为和MySQL一致。与MySQL相同，PolarDB-X默认采用可重复读（Repeatable Read）隔离级别，该级别下更新范围条件会引入间隙锁（Gap Lock）。PolarDB-X基于回滚段的MVCC机制对大事务比较友好，可支持小时级长时间事务、GB级写入量大事务。
### 开源版 vs 企业版
从已有资料来看，PolarDB-X 开源版和企业版的架构一致，共有的核心功能有分布式DDL引擎、私有协议+线程池、扩缩容、扩缩容、读写分离、X-Poxos协议等，开源版额外支持了国产化兼容的功能，企业版提供了更专业更稳健的高可用服务。



# PolarDB-PG

## PolarDB-PG 核心技术
### PolarDB-PG 基本架构
PolarDB-PG采用**存储和计算分离**的架构，所有计算节点共享一份数据，提供分钟级的配置升降级、秒级的故障恢复、全局数据一致性和免费的数据备份容灾服务。**100%兼容PostgreSQL 11（开源 & 企业），PostgreSQL 14（企业），高度兼容Oracle。**
**主要特性**

- 计算与存储分离，共享分布式存储。

采用计算与存储分离的设计理念，满足业务弹性扩展的需求。各计算节点通过分布式文件系统（PolarFileSystem）共享底层的存储（PolarStore），极大降低了用户的存储成本。

- 一写多读，读写分离。

PolarDB集群版采用多节点集群的架构，集群中有一个主节点（可读可写）和至少一个只读节点。当应用程序使用集群地址时，PolarDB通过内部的代理层（PolarProxy）对外提供服务，应用程序的请求都先经过代理，然后才访问到数据库节点。代理层不仅可以做安全认证和保护，还可以解析SQL，把写操作发送到主节点，把读操作均衡地分发到多个只读节点，实现自动的读写分离。对于应用程序来说，就像使用一个单点的数据库一样简单。
**存储计算分离架构概述**![image.png](https://cdn.nlark.com/yuque/0/2023/png/29347574/1692357412825-8ebc9d5f-341c-449f-a2cb-17e6da5ca795.png#averageHue=%23f6f6f6&clientId=u772a70ce-ed52-4&from=paste&id=u1f63aeee&originHeight=958&originWidth=1764&originalType=url&ratio=1.25&rotation=0&showTitle=false&size=101726&status=done&style=none&taskId=u302d3563-d0d8-418a-a78e-be670bf6716&title=)
PolarDB PostgreSQL版是存储计算分离的设计，**存储集群和计算集群可以分别独立扩展**：

- 当计算能力不够时，可以单独扩展计算集群。
- 当存储容量不够时，可以单独扩展存储集群。

基于**Shared-Storage**，主节点和多个只读节点共享一份存储数据，主节点刷脏不能再按照传统的刷脏方式，否则会导致以下问题：

- 只读节点在存储中读取的页面，可能是比较老的版本，不符合当前的状态。
- 只读节点读取到的页面比自身内存中想要的数据要超前。
- 主节点切换到只读节点时，只读节点接管数据更新时，存储中的页面可能是旧的，需要读取日志重新对脏页的恢复。

对于第一个问题，需要有**页面多版本能力**；对于第二个问题，需要主库控制脏页的刷脏速度。
**Shared-Storage带来的挑战**
基于Shared-Storage，数据库由传统的Share nothing，转变成了Shared-Storage架构。需要解决以下问题：

- 数据一致性：由原来的N份计算+N份存储，转变成了N份计算+1份存储。
- 读写分离：如何基于新架构做到低延迟的复制。
- 高可用：如何Recovery和Failover。
- IO模型：如何从Buffer-IO向Direct-IO优化。

**架构原理**
![image.png](https://cdn.nlark.com/yuque/0/2023/png/29347574/1692357412983-9de8b27d-97de-41db-b929-125c489d8bb9.png#averageHue=%23e2e2e2&clientId=u772a70ce-ed52-4&from=paste&id=ue29060be&originHeight=660&originWidth=1272&originalType=url&ratio=1.25&rotation=0&showTitle=false&size=291708&status=done&style=none&taskId=ua5177d75-6f6c-4448-a2d7-989d6254190&title=)基于**Shared-Storage**的PolarDB PostgreSQL版的架构原理如下：

- 主节点为可读可写节点（RW），只读节点为只读（RO）。
- Shared-Storage层，只有主节点能写入，因此主节点和只读节点能看到一致的落盘的数据。
- 只读节点的内存状态是通过回放WAL保持和主节点同步的。
- 主节点的WAL日志写到Shared-Storage，仅复制WAL的meta给只读节点。
- 只读节点从Shared-Storage上读取WAL并回放。
### 不同版本的PolarDB-PG（11 vs 14，开源 vs 企业）
目前，PolarDB开源版支持的是PolarDB for PostgreSQL 11，其与PgSQL的兼容性较好，架构原理与企业版一致。开源版与公共云版共有存储计算分离、一写多读、HTAP混合优化器等功能，但**缺少**OSS外部表存储、全局临时表、全局索引、闪回，以及一些监控和运维的功能。
PolarDB-PG的企业版，又分为适配PG11和PG14的两个内核小版本，各版本、内核小版本支持的功能差异如下：

| **类别** | **功能** | **内核小版本（PolarDB for PostgreSQL 11）** | **内核小版本（PolarDB for PostgreSQL 14）** |
| --- | --- | --- | --- |
| 高性能 | [预读和预扩展](https://help.aliyun.com/zh/polardb/polardb-for-postgresql/read-ahead-and-pre-extension#task-2269303) | V1.1.1 | V14.5.1.0 |
|  | 表大小缓存 | V1.1.10 | V14.5.1.0 |
|  | [Global Plan Cache](https://help.aliyun.com/zh/polardb/polardb-for-postgresql/global-plan-cache) | V1.1.30 | ❌ |
| 高可用 | [只读节点Online Promote](https://help.aliyun.com/zh/polardb/polardb-for-postgresql/online-promote#task-2270675) | V1.1.1 | V14.5.1.0 |
|  | [WAL日志并行回放](https://help.aliyun.com/zh/polardb/polardb-for-postgresql/wal-log-parallel-replay) | V1.1.17 | V14.5.1.0 |
|  | [Persistent Buffer Pool](https://help.aliyun.com/zh/polardb/polardb-for-postgresql/persistent-buffer-pool#task-2272171) | V1.1.1 | ❌ |
|  | [Failover Slot](https://help.aliyun.com/zh/polardb/polardb-for-postgresql/logical-replication-slot-failover#task-2488073) | V1.1.27 | ❌ |
|  | [Resource Manager](https://help.aliyun.com/zh/polardb/polardb-for-postgresql/resource-manager) | V1.1.1 | V14.5.1.0 |
|  | [闪回表](https://help.aliyun.com/zh/polardb/polardb-for-postgresql/table-flashback) | V1.1.22 | ❌ |
| 安全 | [TDE透明数据加密](https://help.aliyun.com/zh/polardb/polardb-for-postgresql/tde#task-2268857) | V1.1.1 | V14.5.1.1 |
| HTAP | [自适应扫描](https://help.aliyun.com/zh/polardb/polardb-for-postgresql/adaptive-scan#task-2270233) | V1.1.17 | ❌ |
|  | [实时物化视图](https://help.aliyun.com/zh/polardb/polardb-for-postgresql/real-time-materialized-views-1#task-2253040) | V1.1.27 | ❌ |
|  | [并行DML](https://help.aliyun.com/zh/polardb/polardb-for-postgresql/parallel-dml-operations#task-2270691) | V1.1.17 | ❌ |
|  | [多级分区表静态裁剪与并行扫描](https://help.aliyun.com/zh/polardb/polardb-for-postgresql/static-pruning-of-multi-level-partitioned-tables-and-parallel-scanning) | V1.1.17 | ❌ |
|  | [PX性能分析工具](https://help.aliyun.com/zh/polardb/polardb-for-postgresql/analyze-tool) | V1.1.22 | ❌ |
| 分区表 | [全局索引](https://help.aliyun.com/zh/polardb/polardb-for-postgresql/global-indexes) | ❌ | V14.6.4.0 |
| 插件 | [decoderbufs](https://help.aliyun.com/zh/polardb/polardb-for-postgresql/decoderbufs#task-2267834) | V1.1.28 | V14.5.1.0 |
|  | [hll](https://help.aliyun.com/zh/polardb/polardb-for-postgresql/hll#task-2488206) | V1.1.28 | V14.5.1.0 |
|  | [hypopg](https://help.aliyun.com/zh/polardb/polardb-for-postgresql/hypopg#task-2266427) | V1.1.28 | V14.5.1.0 |
|  | [log_fdw](https://help.aliyun.com/zh/polardb/polardb-for-postgresql/log-fdw-1#task-2384196) | V1.1.27 | V14.5.1.0 |
|  | [pg_bigm](https://help.aliyun.com/zh/polardb/polardb-for-postgresql/pg-bigm-1#task-1946314) | V1.1.28 | V14.5.2.0 |
|  | [pg_jieba](https://help.aliyun.com/zh/polardb/polardb-for-postgresql/pg-jieba#task-2267899) | V1.1.28 | V14.5.2.0 |
|  | [sequential_uuid](https://help.aliyun.com/zh/polardb/polardb-for-postgresql/sequential-uuid#task-2267470) | V1.1.28 | V14.5.1.0 |
|  | [smlar](https://help.aliyun.com/zh/polardb/polardb-for-postgresql/smlar#task-2264443) | V1.1.28 | V14.5.1.0 |
|  | [wal2json](https://help.aliyun.com/zh/polardb/polardb-for-postgresql/wal2json) | V1.1.29 | V14.5.1.0 |




# PolarDB-O
## PolarDB-O 核心技术
### PolarDB-O 基本架构
PolarDB PostgreSQL版（兼容Oracle）（又称PolarDB-O）和PolarDB-PG的基本架构是一致的，同样采用存储和计算分离、一写多读、读写分离的架构。开发O版的**主要目的**是基于阿里成功经验的Oracle兼容性，兼容研发人员及DBA使用最多的Oracle语法，**避免用户重新学习**。配合ADAM数据库和应用迁移平台，提供工程化流程化的迁移能力，实现迁移前评估、迁移过程数据同步及校验、JAVA程序SQL语法兼容发现、迁移后性能对比等**全链路迁移能力**。O版目前仅有企业版。
### 与Oracle的兼容性
PolarDB PostgreSQL版（兼容Oracle）提供全面的Oracle语法兼容性，采用Share-Everything架构，与Oracle保持一致文件组织架构与多版本并发控制，提供常用Oracle语法支持及Oracle常用特性支持以及OCI原生接口，全面支持助力一键从Oracle迁移上云。PolarDB-O兼容了丰富的表分区功能包括常用的RANGE分区、INTERVAL分区、分区SPLIT和MERGE、分区模版等，基于表分区的全局索引可以极大的提升用户的查询性能。
### 不同版本的PolarDB-O
PolarDB-O有两个大版本：1.0和2.0。2.0版本对PostgreSQL在分布式负载前提下的高并发、高写入负载、并行查询和逻辑复制等方面的性能相比于1.0版本有了进一步提升。2.0高度兼容Oracle语法，支持Oracle常见语法特性以及分区表、事务能力、PL/SQL、包、异构连接等重要功能，并且进一步提升了高并发、高写入负载、并行查询和逻辑复制等方面的性能。[1.0 兼容性说明](https://help.aliyun.com/zh/polardb/polardb-for-oracle/developer-guide)、[2.0 兼容性说明](https://help.aliyun.com/zh/polardb/polardb-for-oracle/development-guide-postgresql-14-compatible)
1.0的兼容性及常用使用说明如下：

| **分类** | **子类** |
| --- | --- |
| [分区表](https://help.aliyun.com/zh/polardb/polardb-for-oracle/overview-74#concept-221598) | [PARTITION BY RANGE](https://help.aliyun.com/zh/polardb/polardb-for-oracle/create-table-partition-by#concept-221638) |
|  | [PARTITION BY HASH](https://help.aliyun.com/zh/polardb/polardb-for-oracle/create-table-partition-by#concept-221638) |
|  | [PARTITION BY LIST](https://help.aliyun.com/zh/polardb/polardb-for-oracle/create-table-partition-by#concept-221638) |
|  | [SUB-PARTITIONING](https://help.aliyun.com/zh/polardb/polardb-for-oracle/create-table-partition-by#concept-221638) |
| [数据类型](https://help.aliyun.com/zh/polardb/polardb-for-oracle/data-types-1#concept-220943) | [NUMBER](https://help.aliyun.com/zh/polardb/numeric-type#concept-220959) |
|  | [VARCHAR2 , NVARCHAR2](https://help.aliyun.com/zh/polardb/polardb-for-oracle/character-types#concept-220994) |
|  | [CLOB](https://help.aliyun.com/zh/polardb/polardb-for-oracle/character-types#concept-220994) |
|  | [BLOB](https://help.aliyun.com/zh/polardb/polardb-for-oracle/binary-types#concept-220999) |
|  | [RAW](https://help.aliyun.com/zh/polardb/polardb-for-oracle/data-types-1#concept-220943) |
|  | [LONG RAW](https://help.aliyun.com/zh/polardb/polardb-for-oracle/data-types-1#concept-220943) |
|  | [DATE](https://help.aliyun.com/zh/polardb/polardb-for-oracle/date-and-time-types#concept-221002) |
| [SQL语法](https://help.aliyun.com/zh/polardb/polardb-for-oracle/overview-7#concept-2038413) | [HIERARCHICAL QUERIES](https://help.aliyun.com/zh/polardb/polardb-for-oracle/define-parent-child-relationships#concept-2367092) |
|  | [SYNONYMS (PUBLIC AND PRIVATE)](https://help.aliyun.com/zh/polardb/polardb-for-oracle/create-synonym#concept-2054932) |
|  | [SEQUENCE GENERATOR](https://help.aliyun.com/zh/polardb/polardb-for-oracle/create-sequence#concept-2054921) |
|  | [HINT](https://help.aliyun.com/zh/polardb/polardb-for-oracle/overview-39#concept-2367901) |
| [函数](https://help.aliyun.com/zh/polardb/polardb-for-oracle/logical-operators#concept-221177) | [DECODE](https://help.aliyun.com/zh/polardb/polardb-for-oracle/utl-encode#concept-221991) |
|  | [ROWNUM](https://help.aliyun.com/zh/polardb/polardb-for-oracle/pseudo-column-rownum#concept-2367059) |
|  | [SYSDATE](https://help.aliyun.com/zh/polardb/polardb-for-oracle/overview-78#concept-221737) |
|  | [SYSTIMESTAMP](https://help.aliyun.com/zh/polardb/polardb-for-oracle/overview-78#concept-221737) |
|  | [NVL](https://help.aliyun.com/zh/polardb/polardb-for-oracle/conditional-expressions#section-rob-ckh-xkt) |
|  | [NVL2](https://help.aliyun.com/zh/polardb/polardb-for-oracle/conditional-expressions#section-gxj-i9c-pnz) |
| 安全 | [Database Firewall Only (SQL/Protect)](https://help.aliyun.com/zh/polardb/polardb-for-oracle/sql-firewalls#task-2319249) |
|  | [VPD](https://help.aliyun.com/zh/polardb/polardb-for-oracle/dbms-rls#concept-221986) |
|  | [PROFILES FOR PASSWORDS](https://help.aliyun.com/zh/polardb/polardb-for-oracle/create-a-new-profile#concept-2367843) |
| [PL/SQL](https://help.aliyun.com/zh/polardb/polardb-for-oracle/overview-82#concept-226345) | [PL/SQL Compatible](https://help.aliyun.com/zh/polardb/polardb-for-oracle/overview-82#concept-226345) |
|  | [NAMED PARAMETER NOTATION FOR STORED PROCEDURES](https://help.aliyun.com/zh/polardb/polardb-for-oracle/overview-14#concept-2368905) |
|  | [TRIGGERS](https://help.aliyun.com/zh/polardb/polardb-for-oracle/create-trigger#concept-2055072) |
|  | [REF CURSORS](https://help.aliyun.com/zh/polardb/polardb-for-oracle/ref-cursor-overview#concept-2370234) |
|  | [IMPLICIT / EXPLICIT CURSORS](https://help.aliyun.com/zh/polardb/polardb-for-oracle/overview-10#concept-2369861) |
|  | [ANONYMOUS BLOCKS](https://help.aliyun.com/zh/polardb/polardb-for-oracle/anonymous-blocks-2#concept-2368968) |
|  | [BULK COLLECT/BIND](https://help.aliyun.com/zh/polardb/polardb-for-oracle/use-the-bulk-collect-clause#concept-2370594) |
|  | [ASSOCIATIVE ARRAYS](https://help.aliyun.com/zh/polardb/polardb-for-oracle/associative-arrays#concept-2370261) |
|  | [NESTED TABLES](https://help.aliyun.com/zh/polardb/polardb-for-oracle/nested-tables#concept-2370269) |
|  | [VARRAYS](https://help.aliyun.com/zh/polardb/polardb-for-oracle/varrays#concept-2370282) |
|  | [PL/SQL SUPPLIED PACKAGES](https://help.aliyun.com/zh/polardb/polardb-for-oracle/overview-82#concept-226345) |
|  | [PRAGMA EXCEPTION_INIT](https://help.aliyun.com/zh/polardb/polardb-for-oracle/pragma-exception-init#concept-2369710) |
|  | [PRAGMA AUTONOMOUS_TRANSACTION](https://help.aliyun.com/zh/polardb/polardb-for-oracle/pragma-autonomous-transaction#concept-2369731) |
|  | [USER DEFINED EXCEPTIONS](https://help.aliyun.com/zh/polardb/polardb-for-oracle/user-defined-exceptions#concept-2369701) |
|  | [OBJECT TYPES](https://help.aliyun.com/zh/polardb/polardb-for-oracle/basic-object-concepts#concept-2370718) |
|  | [SUB-TYPES](https://help.aliyun.com/zh/polardb/polardb-for-oracle/user-defined-pl-or-sql-subtypes#concept-222099) |
| [包](https://help.aliyun.com/zh/polardb/polardb-for-oracle/overview-19#concept-2022341) | [包内置函数](https://help.aliyun.com/zh/polardb/polardb-for-oracle/overview-45#concept-221971) |
| 高级功能 | [AWR使用说明](https://help.aliyun.com/zh/polardb/polardb-for-oracle/overview-26#concept-2104302) |
| [客户端驱动](https://help.aliyun.com/zh/polardb/polardb-for-oracle/download-clients-and-drivers#concept-1112928) | [PolarPlus](https://help.aliyun.com/zh/polardb/polardb-for-oracle/polarplus#task-2389301) |
|  | [JDBC](https://help.aliyun.com/zh/polardb/polardb-for-oracle/jdbc#task-2355396) |
|  | [.NET](https://help.aliyun.com/zh/polardb/polardb-for-oracle/dotnet#task-2356699) |
|  | [ODBC](https://help.aliyun.com/zh/polardb/polardb-for-oracle/odbc#task-2357168) |
|  | [OCI](https://help.aliyun.com/zh/polardb/polardb-for-oracle/oci#task-2358970) |
|  | [PHP](https://help.aliyun.com/zh/polardb/polardb-for-oracle/php#task-2363224) |



# PolarDB-JDBC

## **背景信息 & 使用方法**
JDBC（Java Database Connectivity）为Java应用程序提供了访问数据库的编程接口。PolarDB PostgreSQL版（兼容Oracle）数据库的JDBC是基于开源的PostgreSQL JDBC开发而来，使用PostgreSQL本地网络协议进行通信，允许Java程序使用标准的、独立于数据库的Java代码连接数据库。下载地址：[JDBC驱动](https://static-aliyun-doc.oss-cn-hangzhou.aliyuncs.com/file-manage-files/zh-CN/20230703/ilxl/polardb-jdbc18-42.5.4.0.6.jar)（目前版本42.x）
### Maven配置
可以通过如下命令将PolarDB的JDBC驱动包安装至本地仓库。
```
mvn install:install-file -DgroupId=com.aliyun -DartifactId=<安装的Jar包名> -Dversion=1.1.2 -Dpackaging=jar -Dfile=/usr/local/polardb/share/java/<安装的Jar包名.jar>
```
在Maven的**pom.xml**文件中添加如下依赖（以42.5.4.0.6为例）。
```sql
<dependency>
	<groupId>com.aliyun</groupId>
	<artifactId>polardb-jdbc18</artifactId>
	<version>42.5.4.0.6</version>
</dependency
```


## **与Seata DataSource代理适配需关注的特性**

### 连接级参数功能
以下功能都通过一个连接参数配置，支持的参数如下表所示。所有的新增参数的生效范围都控制为连接级别，随Connection的生命周期生效。

| **参数名** | **说明** |
| --- | --- |
| autoCommit | 开启或关闭参数形式的自动提交。取值如下：
- true（默认）：开启参数形式的自动提交。
- false：关闭参数形式的自动提交。
 |
 | autoCommitSpecCompliant | 是否允许自动提交下继续调用commit/rollback方法。取值如下：
- true（默认）：允许自动提交下继续调用commit/rollback方法。
- false：不允许自动提交下继续调用commit/rollback方法。
 |
 | blobAsBytea | 是否支持Oracle兼容的BLOB。取值如下：
- true（默认）：支持Oracle兼容的BLOB。
- false：不支持Oracle兼容的BLOB。

**说明：Oracle语法兼容1.0版本默认值为false** |
| clobAsText | 是否支持Oracle兼容的CLOB。取值如下：
- true（默认）：支持Oracle兼容的CLOB。
- false：不支持Oracle兼容的CLOB。

**说明：Oracle语法兼容1.0版本默认值为false** |
| collectWarning | 是否收集告警（防止内存溢出）。取值如下：
- true（默认）：收集告警。
- false：不收集告警。
 |
 | defaultPolarMaxFetchSize | 配合MaxFetchSize实现结果集条数控制，默认值为0。 |
 | extraFloatDigits | 小数长度。 |
 | forceDriverType | 强制驱动按照某一种方案去解析。取值为pg、ora、ora11和ora14。 |
 | mapDateToTimestamp | 是否支持将Date类型转为Timestamp。取值如下：
- true（默认）：支持将Date类型转为Timestamp。
- false：不支持将Date类型转为Timestamp。
 |
 | namedParam | 是否支持通过**:xxx**绑定参数。取值如下：
- true：支持通过**:xxx**绑定参数。
- false（默认）：不支持通过**:xxx**绑定参数。
 |
 | oracleCase | 是否返回列名、表名的大写。取值如下：
- false（默认）：不对返回的列名、表名进行转换。
- true：返回的列名、表名直接全部转换成大写。
- strict：返回的列名、表名在字母全部都是小写的情况下转换成大写。
 |
 | resetNlsFormat | 是否支持将**date/timestamp/timestamptz**类型默认按照标准格式去识别。取值如下：
- true（默认）：支持将**date/timestamp/timestamptz**类型默认按照标准格式去识别。
- false：不支持将**date/timestamp/timestamptz**类型默认按照标准格式去识别。
 |
 | unnamedProc | 是否支持匿名块绑定参数功能。取值如下：
- true（默认）：支持匿名块绑定参数功能。
- false：不支持匿名块绑定参数功能。
 |

### 版本路由功能
为了同时支持Oracle语法兼容1.0和Oracle语法兼容2.0两个版本，PolarDB提供了**带有路由功能的JDBC**。即在使用过程中，驱动通过连接数据库的类型自动识别，从而选择对应的驱动。
具体的选择方式如下表所示。

| **动态连接头** | **数据库内核版本** | **连接** |
| --- | --- | --- |
| jdbc:postgresql: | 兼容PostgreSQL 11 | 拒绝 |
|  | 兼容PostgreSQL 14 | 拒绝 |
|  | Oracle语法兼容1.0 | 连接，Oracle语法兼容1.0模式 |
|  | Oracle语法兼容2.0 | 连接，Oracle语法兼容2.0模式 |
| jdbc:polardb: | 兼容PostgreSQL 11 | 连接，兼容PostgreSQL模式 |
|  | 兼容PostgreSQL 14 | 连接，兼容PostgreSQL模式 |
|  | Oracle语法兼容1.0 | 连接，Oracle语法兼容1.0模式 |
|  | Oracle语法兼容2.0 | 连接，Oracle语法兼容2.0模式 |
| jdbc:polardb1: | Oracle语法兼容1.0 | 连接，Oracle语法兼容1.0模式 |
|  | 其他 | 拒绝 |
| jdbc:polardb2: | Oracle语法兼容2.0 | 连接，Oracle语法兼容2.0模式 |
|  | 其他 | 拒绝 |

**说明**
> 其中，jdbc:postgresql:和jdbc:polardb:属于动态连接头，带有数据库自动路由功能。只使用java.sql中的JDBC标准对象，可以实现两个版本的JDBC自动切换。
> 而jdbc:polardb1:和jdbc:polardb2:属于静态连接头，静态连接头会唯一指定驱动的模式，相比于动态连接头效率更高，但是不具备路由的功能。

**NOTE**
> 以下场景可能会引发Oracle语法兼容1.0和Oracle语法兼容2.0两个版本JDBC无法自动切换，需要根据实际场景修改业务代码解决。
> - 不通过Driver而是手动实例化new PgConnection。
> - 直接import使用了com.aliyun.polardb中的对象。

### 数据类型解析

- **Date**类型：64位Date类型的支持。内核支持了64位的Date，数据表示格式与Oracle相同，带有时分秒信息，对应驱动可以以Timestamp的方式去处理该Date。将所有的Date类型（Types.DATE或者DATEOID）映射成Timestamp类型，驱动将Date视为Timestamp进行处理。
- **Interval**类型：支持Oracle模式的Interval输入。PG社区的驱动不支持例如**+12 12:03:12.111**形式的Interval输入，由于目前Oracle模式下该形式是标准输出，所以PolarDB-O支持这种形式的输出。
- **Number**类型：支持Number的GET行为。Java.sql的标准实现中没有getNumber相关的函数，只有getInt等函数。如果一个函数的参数类型是Number，允许使用getInt、setInt、RegisterParam等接口将参数以Int形式传递。
- **Blob**类型：**Blob**处理为Bytea，**Clob**处理为Text。针对Java.sql.Blob和Java.sql.Clob接口的实现。内核已经为Blob、Clob添加了映射，在Java层面也可以按照Bytea、Text的方式去处理。主类实现了getBytes、setBytes、position、getBinaryStream等方法。
### PL/SQL适配

- 支持不带$$符号的存储过程。支持在创建**FUNCTION**/**PROCEDURE**等过程时省略**$$**符号，并支持在语法解析时截断**/**字符。
- 支持冒号变量名作为参数。支持使用**:xxx**这种方式传递参数，其中**xxx**为冒号开头的变量名。
- 支持匿名块绑定参数。
- 支持屏蔽PLSQL的警告信息。防止循环中存储过多的警告信息导致内存超限。



## **使用示例**

### **加载JDBC驱动**
以下命令加载JDBC驱动：
```java
Class.forName("com.aliyun.polardb.Driver");
Class.forName("com.aliyun.polardb2.Driver");
```
**说明：**如果是通过项目导入的方式导入JDBC，以上驱动都会自动注册完成，不需要额外注册。例如，使用Maven Install。
### **连接数据库**
| **参数** | **示例** | **说明** |
| --- | --- | --- |
| URL前缀 | jdbc:polardb:// | 连接PolarDB的URL统一使用**jdbc:polardb://**作为前缀。 |
| 连接地址 | pc-***.o.polardb.rds.aliyuncs.com | PolarDB集群的连接地址，如何查看连接地址参见[查看或申请连接地址](https://help.aliyun.com/zh/polardb/polardb-for-oracle/view-or-apply-for-an-endpoint)。 |
| 端口 | 1521 | PolarDB集群的端口，默认为1521。 |
| 数据库 | polardb_test | 需要连接的数据库名。 |
| 用户名 | test | PolarDB集群的用户名。 |
| 密码 | Pw123456 | PolarDB集群用户名对应的密码。 |

### **查询并处理结果**
访问数据库执行查询时，需要创建一个Statement、PreparedStatment或者CallableStatement对象。使用PreparedStatment示例如下：
```java
PreparedStatement st = conn.prepareStatement("select id, name from foo where id > ?");
st.setInt(1, 10);
resultSet = st.executeQuery();
while (resultSet.next()) {
    System.out.println("id:" + resultSet.getInt(1));
    System.out.println("name:" + resultSet.getString(2));
}
```
### **使用OUT参数**
访问数据库存储过程时，如果要使用带有OUT参数的存储过程，需要创建CallableStatement对象。并使用
registerOutParameter，使用示例如下：
```
jdbc:polardb://pc-***.o.polardb.rds.aliyuncs.com:1521/polardb_test?user=test&password=Pw123456
```
```java
PreparedStatement st = conn.prepareStatement("select id, name from foo where id > ?");
st.setInt(1, 10);
resultSet = st.executeQuery();
while (resultSet.next()) {
    System.out.println("id:" + resultSet.getInt(1));
    System.out.println("name:" + resultSet.getString(2));
}
```
```java
String sql = "CREATE or replace PROCEDURE test_in_out_procedure(a IN integer, b INOUT integer, c OUT integer)\n" +
"AS $$\n" +
"BEGIN\n" +
"    c = a + b;\n" +
"    b = a;\n" +
"return;\n" +
"END;\n" +
"$$;";
conn.createStatement().execute(sql);
CallableStatement stmt = conn.prepareCall("{call test_in_out_procedure(?,?,?)}");
stmt.setInt(1, 1);
stmt.setInt(2, 2);
stmt.registerOutParameter(2, Types.INTEGER);
stmt.registerOutParameter(3, Types.INTEGER);

stmt.execute();

System.out.println("get $2 = " + stmt.getInt(2));
System.out.println("get $3 = " + stmt.getInt(3));

// OUTPUT:
// get $2 = 1
// get $3 = 3
```


## **相关工具适配**

### 适配Hibernate
如果工程使用Hibernate连接数据库，在Hibernate配置文件**hibernate.cfg.xml**中配置PolarDB数据库的驱动类和方言。
**说明：**Hibernate需要为3.6及以上版本才支持PostgresPlusDialect方言。

### Druid连接池
[Druid 1.1.24](https://github.com/alibaba/druid/tags?spm=a2c4g.147247.0.0.2bb6c8ccXHUhrm)之前的版本，需要显式设置**driver name**和**dbtype**参数，如下所示：
```java
dataSource.setDriverClassName("com.aliyun.polardb2.Driver");
dataSource.setDbType("postgresql");
```
**说明：**Druid 1.1.24之前版本没有适配PolarDB，因此dbtype需要设置为postgresql。如果需要在Druid连接池中对数据库密码进行加密，参见[数据库密码加密](https://github.com/alibaba/druid/wiki/%E4%BD%BF%E7%94%A8ConfigFilter#2-%E6%95%B0%E6%8D%AE%E5%BA%93%E5%AF%86%E7%A0%81%E5%8A%A0%E5%AF%86)。（与Seata的druid版本适配没问题）
## **常见问题**
### **如何选择JDBC驱动，是否可以使用开源社区驱动？**
PolarDB-O兼容版在开源PostgreSQL的基础上实现了众多兼容性相关的特性，有些特性需要驱动层配合实现，因此，推荐使用PolarDB的JDBC驱动。相关驱动可以在官网驱动下载页面下载。
### **公共Maven仓库是否有PolarDB JDBC驱动？**
按照官网描述，JDBC驱动需要在官网下载jar包，对于Maven工程需要手动安装该jar包至本地仓库使用，目前仅支持官网下载JDBC驱动包一种方式。
### **如何查看版本号？**
通过运行**java -jar 驱动名**来查看版本号。
### **是否支持在URL中配置多个IP和端口？**
PolarDB PostgreSQL版（兼容Oracle）的JDBC驱动支持在URL中配置多个IP和端口，示例如下：
```sql
jdbc:poalardb://1.2.XX.XX:5432,2.3.XX.XX:5432/postgres
```
**说明：**配置多个IP后，创建连接时会依次尝试通过这些IP创建连接，若都不能创建连接，则连接创建失败。每个IP尝试创建连接的超时时间默认为10s，即connectTimeout，若要修改超时时间，可在连接串中添加该参数进行设置。
### **游标类型如何选择？**
如果是java 1.8之前的JDK，使用Types.REF；如果是java 1.8及其之后的版本，可以使用Types.REF_CURSOR。
### **是否支持默认返回大写的列名？**
可以在JDBC连接串中添加参数**oracleCase=true**，该参数会将返回的列名默认转换为大写。该特性可能需要在后续与Seata的EscapeHandler功能做跟进。
示例如下：
```sql
jdbc:poalardb://1.2.XX.XX:5432,2.3.XX.XX:5432/postgres?oracleCase=true
```


# 参考

> 官网
> [PolarDB - 企业版 文档大全](https://help.aliyun.com/zh/polardb)
> [PolarDB-X 开源版](https://www.polardbx.com/product?type=PolarDB-X)    [Github仓库](https://github.com/polardb/polardbx-sql)
> [PolarDB-PG  开源版](https://www.polardbx.com/product?type=PolarDB-PG)    [Github仓库](https://github.com/ApsaraDB/PolarDB-for-PostgreSQL)
> [PolarDB-PG & PoalrDB-MySQL 企业版](https://help.aliyun.com/apsara/enterprise/v_3_18_0/polardb/user-guide/compute-node-specifications-1.html)
> [PolarDB-X 企业版](https://help.aliyun.com/apsara/enterprise/v_3_18_0/drds/user-guide-4/log-on-to-the-cloud-native-distributed-database-console-1.html)
> 媒体
> [PolarDB-X知乎公众号](https://www.zhihu.com/org/polardb-x)
> [PolarDB微信公众号](https://mp.weixin.qq.com/s/Btk-FUHGycDI7pnVtG2cIw)
> PolarDB的架构
> [PolarDB-X 简介](https://zhuanlan.zhihu.com/p/290053012)
> [PolarDB-X：云原生分布式数据库](https://zhuanlan.zhihu.com/p/343454525)
> [PolarDB PostgreSQL 架构原理](https://zhuanlan.zhihu.com/p/408493824)
> PolarDB-X 2.0 的ACID实现（什么是MDL? 什么是双版本元数据？ 什么是同城三机房和三地五中心？PolarDB-X的HA如何实现？）
> [《PolarDB-X Online Schema Change》](https://zhuanlan.zhihu.com/p/341685541)
> [《PolarDB-X：让“Online DDL”更Online》](https://zhuanlan.zhihu.com/p/347885003)
> [《PolarDB-X 一致性共识协议 —— X-Paxos》](https://zhuanlan.zhihu.com/p/302845832)
> [《PolarDB-X 存储架构之“基于Paxos的最佳生产实践”》](https://zhuanlan.zhihu.com/p/315596644)
> PolarDB-X 2.0 的分布式事务实现（XA和2PC有什么区别和联系？什么是TSO? 什么是HLC? 什么是MVCC？ ）
> [《无处不在的 MySQL XA 事务》](https://zhuanlan.zhihu.com/p/372300181)
> [《InnoDB事务 - 从原理到实现》](https://zhuanlan.zhihu.com/p/365415843)
> [《PolarDB-X 强一致分布式事务原理》](https://zhuanlan.zhihu.com/p/329978215)
> [《分布式数据库中的一致性与时间戳》](https://zhuanlan.zhihu.com/p/360690247)
> [《PolarDB-X 全局时间戳服务的设计》](https://zhuanlan.zhihu.com/p/360160666)
> [《PolarDB-X 分布式事务的实现（一）》](https://zhuanlan.zhihu.com/p/338535541)
> [《PolarDB-X 分布式事务的实现（二）InnoDB CTS 扩展》](https://zhuanlan.zhihu.com/p/355413022)
> [《PolarDB-X 分布式事务的实现（三）：异步提交优化》](https://zhuanlan.zhihu.com/p/411794605)
> [《PolarDB-X 分布式事务的实现（四）：跨地域事务》](https://zhuanlan.zhihu.com/p/415744064)



