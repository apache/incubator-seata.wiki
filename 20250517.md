参会人：清铭，陈健斌，江坷，树杰，明俊，靖浏，jsbxyyx等

会议时间：2024/05/17

下次会议时间：2025/05/31 ReleaseManager: jingliu

如有时间变更，再另行通知，请订阅邮件列表：[dev@seata.apache.org](mailto:dev@seata.apache.org)、[notifications@seata.apache.org](mailto:notifications@seata.apache.org)

# 一、安全合规

- seata 项目安全漏洞 @清铭 
  - 客户端-服务端，固定密钥问题，2.3版本来不及，放在后续迭代修复

  - 后续第三方依赖漏洞，走迭代修复

  - 20250208 raft，压缩 CVE漏洞 2.3解决，apache隐私合规已解决

  - 20250308：新增序列化漏洞（jackson），GO SDK发版本markdown缺少license，Java SDK也存在

  - 20250322: 
  
    2.3 2个CVE关闭
    
    secretkey增加安全页面

    jackson漏洞已经修复

    依赖漏洞，发布github issue

    降低任务门槛，让更多的开发者参与到社区
    
    license: https://github.com/apache/incubator-seata/pull/7232 已经合并

  - 20250426

    - CVE漏洞 jackson漏洞已解决
  - 20250517
    - CVE漏洞ready, 2.4.0 再发布，依赖漏洞10几个等待处理，需要持续修复


- Apache Logo：Seata的Logo加上Apache元素。@清铭

# 二、活动/运营信息同步

- 开源之夏议题，具体可以参考[dev@seata.apache.org](mailto:dev@seata.apache.org)；
  - 目前课题都已经完成，后续需要推进进行版本合并 2.4版本合并
  - 发布
- ALC hangzhou活动；
- Google开源之下议题
  - 20250208 @jianbin 提交了课题 
    客户端连接池管理 @qingming

  20250308: @jiangke

  1.Extend multi-raft cluster mode

  2.Unlocking the Power of Metadata in Apache Seata From Load Balancing to Advanced Routing

  3.Enhancing Connection Pool Management for Apache Seata AT/XA Transaction Modes

  20250426
    
    - 0429 同步排名结果
  20250517
    - 选题公布结果 @健斌 文档协作待发布 @清铭 @江坷 待拉取会议


# 三、官网/文档

- download 页面整改 @yixia @qingming

  20250426
    - 已经修改，待2.4.0发版再修改
  0517
    - 隐私限制不允许加载外链，安全策略已经禁止外链，需要整治，待check。例如saga状态设计器的图片已经加载不出来了，
    - 已指派issue（1.saga状态） ，文章图片本地化.秋枫哥正在解决

- 文档：博客问题:@刘秋枫 官网文档目前是整体一篇，需要治理下
  
  20250517
  - 博客整体一篇连接在一起，待check @刘秋枫 解决中
  - 微信公众号2.3.0 待补发 @亦夏 暂无进展
  - 开源之夏公众号待补发，转发群里 @清铭

- 2.0与2.1的新feature的需要一些博客pr，发布在官网，公众号等渠道

  - api重构 设计文档发布到官网，然后再编写一篇博客 @瑞姗

    20241228: 待同步进度

    20250111: @jiawei

    20250208: 待处理

    20250322: 进行中
    20250517: @jiawei 暂无进展

  - seata-k8s @祥琨 - 暂无进展 跟k8s项目合并一起
    20250517: @鹏宇 review现有文档，英文文档需要补充，总体需要放在官网
  
  - seata默认序列化优化 @亦夏 2.3一起发布

    20250111: test case 2.3发版本要求全部通过
    20250517: @亦夏 博客待补充 暂无进展

  - 2.3新增fastjson2和apache fury序列化博客 @树杰 进行中

    20250111: @树杰 进行中

    20250426: @树杰 进行中
    20250517 @树杰 差不多了，待发布
    
  - nameserver架构原理/raft 博客 -> 文档

    20241228: 待处理

    20250111: 待处理 @junmin @jianbin

    20250208: 延后处理，优先代码

    20250322: 待2.4进入发版后开始

    20250426: @jianbin 待2.4.0发布再处理
    20250517 @jianbin 待2.4.0发布再处理，文档和视频，包含控制台，2.4特性；官网前端需要开发，放视频，需评测如何放。实在不行单独发




# 四、发版信息

## 发版规则

1. 大版本计划改为每个版本有一个重点feature,只要这个重点feature完成,就可以考虑发大版本
2. 如果没有达到第一点要求,release manager认为将bugfix和optimize的commits梳理后merge到小版本上进行pr提交,测试,验证,然后进行独立的小版本release. 

## 2.4版本 

1. 配置中心 P1 @yicheng
    20250111: @jiangke

    20250208: pr已提交 https://github.com/apache/incubator-seata/pull/7147

    20250308: 移到2.5

2. GRPC Naming sever支持，sever里面把console拿掉 P1 @jianbin

  20250222: 时间过长，移到2.5

  20250517: @正涛 发版信息：孵化器因为license问题需要修复，ci已经通过，会再发一个邮件投票（带rc，不带round）。失败投票还需关闭
  server 非apache的外部license内容需要复制进来，目前的模式类似kafka；license变更简单化手段，无license文件依赖理论上需移除;
  是否毕业，流程check（社区成熟度），主要精力放在毕业上


## 2.5 版本

  1. @jiangke raft配置中心 P0 
     check 下来同步

  2. 控制台增加事务分组管理，集群状态管理与监控，事务统计 P0
     - 20250517 jianbin qiufeng 前端框架待替换

  3. 权限增强：初始账号问题，客户端和服务端私有协议鉴权 P1
    - 20250517 清铭 无前置，可以开始开发

  4. server: spring web端口去掉 7091，统一使用8091端口 P0
    - 20250517 正在review，在测试

  5. GRPC 覆盖私有协议，控制台到server的api未支持grpc。inner接口采用grpc。 依赖（4）P1
    - 20250517 内部调用还在走http，依赖第4个，可能先走http2


​
# 五、质量建设

- 兼容性测试@王良 @熊靖浏

  目标：兼容性测试需要包含：jdk、mysql-driver，arch等，确保在各个环境下稳定运行

  整体依赖集成测试的进度

  20241116，在e2e模块实现mysql-driver不同版本的兼容性测试

  20241130：后续调研是否能满足在相同sample中根据不同mysql-driver跑多个流水线

  20250111: 增加issue，考虑社区新人认领

  20250208: 提issue @wangliang，考虑社区新人认领

  20250222: 提issue @qingming，考虑社区新人认领

  20250308: 已经提issue https://github.com/apache/incubator-seata/issues/7178

  20250322: 社区已认领

  20250426: 尽量兼容低版本依赖库
  20250517: YongGoose 暂无进展


- BenchMark @亦夏 

  目标：建立seata性能基线、能够获取到当前系统/服务的性能以及变化，并且进行图形化输出；支持火焰图、trace、基准比对，异常预警等能力；

  进度：已完成：提交第一版pr，支持微基准、profiler能力，后续：压力、吞吐量测试需要new出不同的seataClient，依赖api改造

  20241019：Seata多client进度延期，先简单出一版基准的测试，支持namingserver benchmark建设 @亦夏

  20250222：暂无进展

  20250426：待同步
  20250517：暂无进展

# 六、其他讨论事项

- 支持IO_uring https://github.com/apache/incubator-seata/issues/7063

  20241228：待认领

  20250208: @jingliu 增加netty-uring的依赖

  20250222：设计完成，待开始编码

  20250308：暂无进展

  20250322: @jingliu 开始中

  20250426：@jingliu 进行中
  20250517: 测试中

- 支持RemoteClient注册事件监听 https://github.com/apache/incubator-seata/issues/7058

  20241228：1，加listener 2，通过channel增加映射关系 待认领

  20250111: review https://github.com/apache/incubator-seata/pull/7095

  20250208: review @jianbin

  20250222：review中 @jianbin

  20250308：review中 @jianbin

  20250322: review完成，移到2.5

  20250426：待2.4.0发版后合并
  20250517: YongGoose 下来沟通，两个pr已经完成一个 jianbin 待review

- seata-go 1.5.2 功能对齐 https://github.com/apache/incubator-seata/pulls?q=is%3Apr+label%3Amultilingual+is%3Aclosed 

  - saga功能，feature/saga，60-70% 

    20241130：近期拉会重启该任务

    20250111: 2个待ci合并pr。

  - 日志优化，待认领；

  - 功能对齐

    20241130：目前正在check跟seata-java的功能，分发任务中

    20241228：待同步进度

    20250111: 1.5.2对齐，pr已合并，再发版本。待发邮件。saga先实现，稳定性，单元测试，集成测试增加。

    20250208: 先发一个版本。一阶段投票过了，在二阶段投票。

    20250222：发邮件发起二阶段投票 @yuecai

    20250308：bugfix，二阶段投票进行中

    20250322: 二阶段投票已发，待投票。主线saga模式开发
    20250517: 树杰 带summer code，目前已经有一个同学在开发grpc，不要和summer code重合

- jdk19+ 虚拟线程适配 @云清

  1. 去除非单例模式的synchronized关键字，改为ReentrantLock [[Prevent virtual thread pinned · Issue #6724 · apache/incubator-seata (github.com)](https://github.com/apache/incubator-seata/issues/6724)](https://github.com/apache/incubator-seata/issues/6724)

     20241116: 分两波，1）synchronized修改进度90% 2）虚拟线程适配

     20241130：synchronized pinned虚拟线程问题已经解决，目前正在测试

     20241228：除了saga，其它已经可以review

     20250208: 已合并，线程池梳理统一用于支持虚拟线程，考虑SPI。先放在镜像里面。反射不太优雅。@yunqing

     20250222：saga模块pr已提交，待review https://github.com/apache/incubator-seata/pull/7174

     20250308：review中

     20250322: review中，虚拟线程适配优先级更高一点

     20250322: 待同步

  2. 梳理seata client+server 中所有线程池，将线程池统一使用一个threadpoolfactory构建，以便在不同的java版本上使用不同的线程池，比如高版本可以统一为虚拟线程池

     20241130：还未开始

     20241228：还未开始，参考kafka

     20250222：待同步

     20250308：未开始

     20250322: 待同步
  3. 20250517: 暂无进展

- 控制台增加undolog查看的白屏界面（注意压缩场景），方便查看前后对比，手动解undolog？

  20241130: 后续发布任务，控制台复制粘贴undolog rollback info后自动解开，待发布任务

  20241228: 提issue，待认领

  20250111: 提issue，待认领

  20250208: 提issue @jsbxyyx

  20250222：待认领

  20250308：待认领 https://github.com/apache/incubator-seata/issues/7144

  20250322: 录视频使用控制台
  20250517：待拆分认领

- tm/rm 注册失败需要返回原因 @明华（依赖多版本协议支持及协议协商）
  20241016: pr已提交，待review

  20241130: 2.3发完后再进行review，先处理ci问题，2.4开始client记录server版本，以便对server一些逻辑兼容

  20241214: 放2.4再合并

  20241228：待同步进度

  20250208：依赖“批量删除undolog”

  20250222：review @qingming

  20250308：review中 https://github.com/apache/incubator-seata/pull/7000

  20250322: review中，不兼容场景客户端比服务端新

  20250426: 不兼容场景客户端比服务端新已合并。补充测试case（新旧版本多场景） 
  20250517: 还在单测阶段

- 全局统一json工具

  20241019：任务已经发布，待认领

  20250222：jackson，fastjson统一工具类，全局序列化工具类 
    
    https://github.com/apache/incubator-seata/issues/6937

  20250308：待同步
  20250517: 待认领

# 后续规划

