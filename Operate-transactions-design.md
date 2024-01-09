# 1. 分布式事务现状

随着分布式系统的广泛应用，分布式事务的需求也越来越多，场景也越来越复杂，针对不同的场景，也出现了各种各样的分布式事务解决方案，Seata也提供了四种事务模式：AT、TCC、XA、SAGA。

但是，随着复杂性的不断提升，开发分布式事务的难度也越来越大。在实际开发和应用过程中，经常会出现一些异常情况，或遗漏的地方，导致部分事务因异常而无法继续执行。从而导致系统中的部分数据没有达成一致性，以及部分数据被锁住的情况，最终导致系统局部功能不可用。


# 2. 人工介入处理分布式事务

当系统中的分布式事务出现异常情况的时候，往往需要人工介入处理，然而，目前Seata的控制台并没有操作事务的功能。那么，就需要添加相应的功能了。


# 3. Seata控制台操作事务的功能需求分析

Seata存在四种模式：AT、TCC、XA、SAGA，和三种重要数据：全局事务数据、分支事务数据、分布式锁数据，其中，全局事务数据和分支事务数据都存在非常多的状态。

针对不同的模式、不同的数据、不同的状态，都需要不同的操作。

## 3.1. 数据状态梳理：

### 1）全局事务状态：
- Begin：刚开启全局事务，分支事务可能正在执行或未执行
- Committing：正在提交（所有分支事务执行完后，TM向TC发起全局提交）
- CommitRetrying：提交分支事务返回的不是 `PhaseTwo_Committed` 跟 `PhaseTwo_CommitFailed_Unretryable`，或者分支事务提交出现异常，设置为该状态
- Rollbacking：正在回滚（TM发起全局回滚，TC接受后更改的状态）
- TimeoutRollbacking：定时任务检查出该全局事务超时后设置
- 某个分支事务回滚时出现异常或返回的分支状态不是 `PhaseTwo_Rollbacked` 或 `PhaseTwo_RollbackFailed_Unretryable`（比如返回的是XA分支重试状态或者 `PhaseTwo_RollbackFailed_Retryable`）：会设置如下状态
  - TimeoutRollbackRetrying：回滚失败且全局事务超时（通常是被定时任务检查出的）
  - RollbackRetrying：回滚失败但全局事务并没有超时
- AsyncCommitting：TC在提交时，如果可以异步提交便异步提交，仅仅针对AT模式
- Committed：最终状态，已经成功提交
- CommitFailed：最终状态，提交分支事务返回PhaseTwo_CommitFailed_Unretryable时会设置
- Rollbacked：最终状态，已经成功回滚
- TimeoutRollbacked：最终状态，所有分支事务已经成功回滚，不过后续发现全局事务超时
（`SessionStatusValidator.isTimeoutGlobalStatus()`进行判断）
- RollbackFailed：最终状态，回滚分支事务时返回 `PhaseTwo_RollbackFailed_Unretryable` 或者定
时任务重试回滚时超时（超过 MAX_ROLLBACK_RETRY_TIMEOUT ）
- TimeoutRollbackFailed：最终状态，回滚分支事务返回 `PhaseTwo_RollbackFailed_Unretryable` 且全局事务超时
- Finished：最终状态，当 `GlobalSession` 为空会进行标识（不一定会持久化），在 `SAGA` 模式在分支
事务返回 `PhaseOne_Failed` 会进行持久化
- CommitRetryTimeout：最终状态，定时任务重试提交超时，不会持久化，仅仅做通知
- RollbackRetryTimeout：最终状态，定时任务重试回滚超时，不会持久化，仅仅做通知

### 2）分支事务状态：
- Registered：注册分支
- PhaseOne_Done：仅仅AT模式，分支事务commit时设置（不一定会，根据配置）
- PhaseOne_Failed：分支事务执行失败，分支事务rollback时设置（肯定会）
- PhaseOne_Timeout：未使用
- PhaseTwo_Committed：TC向RM发送分支事务提交，提交成功后RM返回该状态（不会持久化，直接remove分支）
- PhaseTwo_CommitFailed_Retryable：TC向RM发送分支事务提交，提交失败后RM返回该状态（不同模式处理具体不同）（不会持久化，全局事务会持久化相应状态，见上）
- PhaseTwo_CommitFailed_Unretryable：TC向RM发送分支事务提交，分支事务提交出现异常返回该状态（不同模式处理具体不同）（不会持久化，全局事务会持久化相应状态，见上）
- PhaseTwo_Rollbacked：TC向RM发送分支事务回滚，回滚成功后RM返回该状态（不会持久化，直接remove分支）
- PhaseTwo_RollbackFailed_Retryable：TC向RM发送分支事务提交，提交失败后RM返回该状态（不同模式处理具体不同）（不会持久化，全局事务会持久化相应状态，见上）
- PhaseTwo_RollbackFailed_Unretryable：TC向RM发送分支事务提交，分支事务提交出现异常返回该状态（不同模式处理具体不同）（不会持久化，全局事务会持久化相应状态，见上）
- PhaseTwo_CommitFailed_XAER_NOTA_Retryable：针对XA提交失败重试（不会持久化，不过全局事务会设置为重试状态）
- PhaseTwo_RollbackFailed_XAER_NOTA_Retryable：针对XA回滚失败重试（不会持久化，不过全局事务会设置为重试状态）