## Fury调研情况说明

### License情况

Apache License 2.0许可协议，包含License（BSD-3-Clause licenses、MIT licenses）均为A类许可，无License集成问题



### 框架介绍

Fury是一个基于JIT的高性能多语言原生序列化框架，专注于提供极致的序列化性能和易用性：

- 支持主流编程语言如Java/Python/Scala/Golang/JavaScript/Rust，其它语言可轻易扩展；
- 多语言/跨语言**自动序列化任意对象**，无需创建IDL文件、手动编译schema生成代码以及将对象转换为中间格式；
- 多语言/跨语言自动序列化共享引用和循环引用，用户只需要关心对象，不需要关心数据重复或者递归错误；
- 基于**JIT动态编译**技术在运行时自动生成序列化代码优化性能，增加方法内联、代码缓存和死代码消除，减少虚方法调用/条件分支/Hash查找/元数据写入等，提供相比其它序列化框架20~200倍以上的性能；
- **Zero-Copy序列化支持**，支持Out of band序列化协议，支持堆外内存读写；
- 提供缓存友好的二进制随机访问行存格式，支持跳过序列化和部分序列化，并能和列存自动互转;

### 测试对比情况（JDK、Seata、Kryo、Hessian、Protobuf、Fury、FastJson2）

测试环境说明

- OS: win10
- JDK: 1.8.0_381
- JMH: 1.37
- Seata: 2.1.0-SNAPSHOT

选择的序列化工具和对应版本

- JDK：1.8.0_381（同上）
- Seata：2.1.0-SNAPSHOT（同上）
- Kryo：5.4.0，kryo-serializers（0.45）
- Hessian：4.0.63
- Protobuf：3.16.3
- Fury：0.6.0

以上存在白名单限制的均已开启，测试场景包括序列化的吞吐量对比（序列化和反序列化）、集成Seata后的事务吞吐量对比（TODO）



#### 序列化吞吐量对比

主要是针对Seata内部RPC调用的数据对象进行序列化和反序列化的吞吐量测试，主要分为简单结构对象（属性基本为简单类型，对应基础RPC消息的场景）、嵌套对象（包含自定义对象属性，对应开启批量消息传输的场景）和复杂多重嵌套对象（对应UndoLog的序列化场景）：

测试参数：Warmup （iterations 5，time 5s）， Measurement（iterations 10，time 5s），Threads 1 and 4

1. 简单结构对象（以BranchRegisterRequest为例子）

   - 对象结构说明

     ```java
     {
         private String xid;
         //Enum Object
         private BranchType branchType = BranchType.AT;
         private String resourceId;
         private String lockKey;
         private String applicationData;
     }
     ```

- 测试结果展示

  - 相同对象序列化后大小对比

    ```json
    kryo byte length: 118
    seata byte length: 120
    fury byte length: 123
    protobuf byte length: 182
    fastjson2 byte length: 245
    hessian byte length: 295
    jdk byte length: 788
    ```

  - 序列化ms单位吞吐量情况

    - 单线程

      ![](https://img.acoder.tech/GoodBoyCoder/images/main/img/2024%2F09%2F20240905232445.png)

      ![](https://img.acoder.tech/GoodBoyCoder/images/main/img/2024%2F09%2F20240905232731.png)

    - 单线程（JDK17）

      ![](https://img.acoder.tech/GoodBoyCoder/images/main/img/2024%2F09%2F20240906224841.png)

    - 多线程（Threads 4）

      ![](https://img.acoder.tech/GoodBoyCoder/images/main/img/2024%2F09%2F20240905233746.png)

      ![](https://img.acoder.tech/GoodBoyCoder/images/main/img/2024%2F09%2F20240905233900.png)

  - 反序列化ms单位吞吐量情况

    - 单线程

      ![](https://img.acoder.tech/GoodBoyCoder/images/main/img/2024%2F09%2F20240906000538.png)

      ![](https://img.acoder.tech/GoodBoyCoder/images/main/img/2024%2F09%2F20240906000701.png)

    - 单线程（JDK17）

      ![](https://img.acoder.tech/GoodBoyCoder/images/main/img/2024%2F09%2F20240906223817.png)

    - 多线程（Threads 4）

      ![](https://img.acoder.tech/GoodBoyCoder/images/main/img/2024%2F09%2F20240906004324.png)

    ![](https://img.acoder.tech/GoodBoyCoder/images/main/img/2024%2F09%2F20240906004426.png)

1. 较复杂的嵌套对象（以BatchResultMessage为例子）

   - 对象结构说明

     ```java
     BatchResultMessage {
         //AbstractResultMessage为与测试1结构相似的消息
         private List<AbstractResultMessage> resultMessages = new ArrayList<>();
         private List<Integer> msgIds = new ArrayList<>();
     }
     ```

   - 测试结果展示

     - 相同对象序列化后大小对比

       ```json
       kryo byte length: 47
       seata byte length: 50
       fury byte length: 53
       protobuf byte length: 290
       fastjson2 byte length: 347
       hessian byte length: 470
       jdk byte length: 1300
       ```

     - 序列化ms单位吞吐量情况

       - 单线程

         ![](https://img.acoder.tech/GoodBoyCoder/images/main/img/2024%2F09%2F20240906171221.png)

         ![](https://img.acoder.tech/GoodBoyCoder/images/main/img/2024%2F09%2F20240906171320.png)

       - 单线程（JDK17）

         ![](https://img.acoder.tech/GoodBoyCoder/images/main/img/2024%2F09%2F20240906221628.png)

       - 多线程（Threads 4）

         ![](https://img.acoder.tech/GoodBoyCoder/images/main/img/2024%2F09%2F20240906172527.png)

       ![](https://img.acoder.tech/GoodBoyCoder/images/main/img/2024%2F09%2F20240906172627.png)

     - 反序列化ms单位吞吐量情况

       - 单线程

         ![](https://img.acoder.tech/GoodBoyCoder/images/main/img/2024%2F09%2F20240906173930.png)

         ![](https://img.acoder.tech/GoodBoyCoder/images/main/img/2024%2F09%2F20240906174029.png)

       - 单线程（JDK17）

         ![](https://img.acoder.tech/GoodBoyCoder/images/main/img/2024%2F09%2F20240906222654.png)

       - 多线程（Threads 4）

         ![](https://img.acoder.tech/GoodBoyCoder/images/main/img/2024%2F09%2F20240906192033.png)

       ![](https://img.acoder.tech/GoodBoyCoder/images/main/img/2024%2F09%2F20240906192124.png)

2. 复杂多重嵌套对象（BranchUndoLog）

   - 对象结构说明

     ```java
     /**
      * 具体结构详见源码, 主要嵌套结构简单说明如下
      * https://raw.githubusercontent.com/apache/incubator-seata/2.x/rm-datasource/src/main/java/org/apache/seata/rm/datasource/undo/BranchUndoLog.java
     **/
     BranchUndoLog -> SQLUndoLog -> TableRecords -> List<Row> -> List<Field> -> Object
     ```

   - 测试结果展示

     - 相同对象序列化后大小对比

       ```json
       protobuf byte length: 86
       fury byte length: 96
       fastJson2 byte length: 271
       kryo byte length: 281
       fastjson byte length: 356
       jackson byte length: 877
       ```

     - 序列化ms单位吞吐量情况

       - 单线程

         ![](https://img.acoder.tech/GoodBoyCoder/images/main/img/2024%2F09%2F20240906211444.png)

         ![image-20240906211545209](C:\Users\GoodBoyCoder\AppData\Roaming\Typora\typora-user-images\image-20240906211545209.png)

       - 单线程（JDK17）

         ![](https://img.acoder.tech/GoodBoyCoder/images/main/img/2024%2F09%2F20240906220444.png)

       - 多线程（Threads 4）

         ![](https://img.acoder.tech/GoodBoyCoder/images/main/img/2024%2F09%2F20240906212427.png)

         ![](https://img.acoder.tech/GoodBoyCoder/images/main/img/2024%2F09%2F20240906212528.png)

     - 反序列化ms单位吞吐量情况

       - 单线程

         ![](https://img.acoder.tech/GoodBoyCoder/images/main/img/2024%2F09%2F20240906213522.png)

         ![image-20240906213615841](C:\Users\GoodBoyCoder\AppData\Roaming\Typora\typora-user-images\image-20240906213615841.png)

       - 单线程（JDK17）

         ![](https://img.acoder.tech/GoodBoyCoder/images/main/img/2024%2F09%2F20240906215520.png)

       - 多线程（Threads 4）

         ![](https://img.acoder.tech/GoodBoyCoder/images/main/img/2024%2F09%2F20240906214431.png)

         ![](https://img.acoder.tech/GoodBoyCoder/images/main/img/2024%2F09%2F20240906214519.png)

#### 集成事务吞吐量对比
测试环境：JDK 17.0.18 / JDK 1.8.0_482，32 并发线程，Seata2.6 Release版本
##### 1. TPC-C 端到端测试（含数据库）

此场景包含完整的分布式事务链路：应用 → Seata TC → 数据库，测试真实的事务情况。

###### 1.1 JDK 17 结果

| 序列化器 | 实际 TPS | 平均延迟 (ms) | P95 (ms) | P99 (ms) | 最大延迟 (ms) | 总事务数 |
|---------|--------:|------------:|--------:|--------:|------------:|--------:|
| **FORY** | **179.6** | **178.3** | **361.7** | **522.5** | **1,417** | 32,330 |
| **FASTJSON2** | 177.5 | 180.5 | 370.9 | 528.7 | 5,191 | 31,953 |
| **SEATA** | 172.9 | 185.2 | 376.6 | 540.1 | 5,195 | 31,122 |
| **PROTOBUF** | 170.1 | 188.3 | 384.5 | 549.4 | 5,112 | 30,619 |
| **HESSIAN** | 163.8 | 195.6 | 420.4 | 619.1 | 5,127 | 29,485 |

###### 1.2 JDK 8 结果

| 序列化器 | 实际 TPS | 平均延迟 (ms) | P95 (ms) | P99 (ms) | 最大延迟 (ms) | 总事务数 |
|---------|--------:|------------:|--------:|--------:|------------:|--------:|
| **FASTJSON2** | **176.4** | **181.7** | **372.0** | 544.3 | 5,163 | 31,757 |
| **PROTOBUF** | 168.3 | 190.3 | 385.2 | **563.8** | 5,587 | 30,302 |
| **SEATA** | 167.3 | 191.6 | 397.2 | 580.0 | 5,155 | 30,115 |
| **FORY** | 167.0 | 191.8 | 399.7 | 633.5 | 5,218 | 30,068 |
| **HESSIAN** | 160.1 | 200.1 | 440.4 | 653.3 | 5,282 | 28,816 |

###### 1.3 含 DB 场景结果小结

- **数据库成为主要瓶颈**：各方案 TPS 均在 160~180 之间，差距被压缩到 **~10%**
- **JDK 17 下 FORY 表现最好**，TPS 179.6，且最大延迟仅 **1,417 ms**，远低于其他方案的 5,100+ ms 的尾部延迟
- **JDK 8 下 FASTJSON2 领先**，FORY 在 JDK 8 下退步明显（P99 延迟 633 ms vs JDK 17 的 522 ms），与 FORY 需要 JDK 17+ 特性优化有关
- **HESSIAN 稳居末位**，两个 JDK 版本下均为最慢

---

##### 2. TPC-C 端到端测试（不含数据库 — Remote RPC Only）

此场景关闭数据库，仅测试 Seata 事务协调链路中的 RPC + 序列化开销，更能体现序列化方案的真实差异。

###### 2.1 JDK 17 结果

| 序列化器 | 实际 TPS | 平均延迟 (ms) | P95 (ms) | P99 (ms) | 最大延迟 (ms) | 总事务数 |
|---------|--------:|------------:|--------:|--------:|------------:|--------:|
| **HESSIAN** | **400.8** | **79.9** | **155.0** | **197.9** | **399** | 72,138 |
| **FORY** | 343.3 | 93.3 | 178.5 | 240.9 | 460 | 61,787 |
| **FASTJSON2** | 323.2 | 99.1 | 184.7 | 237.3 | 798 | 58,176 |
| **PROTOBUF** | 307.2 | 104.2 | 200.2 | 258.1 | 1,389 | 55,294 |
| **SEATA** | 294.3 | 108.8 | 221.8 | 294.4 | 538 | 52,974 |

###### 2.2 JDK 8 结果

| 序列化器 | 实际 TPS | 平均延迟 (ms) | P95 (ms) | P99 (ms) | 最大延迟 (ms) | 总事务数 |
|---------|--------:|------------:|--------:|--------:|------------:|--------:|
| **HESSIAN** | **340.8** | **93.9** | 198.4 | 271.7 | 495 | 61,348 |
| **FASTJSON2** | 332.4 | 96.3 | **186.4** | **246.2** | **452** | 59,823 |
| **SEATA** | 310.9 | 103.0 | 204.1 | 272.9 | 705 | 55,953 |
| **FORY** | 304.9 | 105.1 | 203.2 | 267.0 | 503 | 54,875 |
| **PROTOBUF** | 293.8 | 108.9 | 212.2 | 268.7 | 441 | 52,892 |

###### 2.3 不含 DB 场景结果小结

> **HESSIAN 在单纯序列化测试中表现不是很好，但在 RPC 端到端测试中却大幅领先（有点奇怪）**

- **HESSIAN** 在 JDK 17 下 TPS 达 **400.8**，比第二名 FORY 高 **16.8%**
- **FORY** 在 JDK 17 下排名第二（343.3 TPS），但在 JDK 8 下滑到第四（304.9 TPS），**JDK 版本敏感度高**
- **FASTJSON2** 两个 JDK 版本下都表现稳定，JDK 8 下 P95/P99 甚至优于 HESSIAN
- **SEATA 内置序列化**在去 DB 场景下表现一般；JDK 8 下因少了 FORY 的竞争反而升至第三


