# 控制台操作事务功能设计

## 全局事务状态分为三⼤类：
- **重试：** GlobalStatus.Committing, GlobalStatus.CommitRetrying, GlobalStatus.Committed，
GlobalStatus.TimeoutRollbacking,GlobalStatus.TimeoutRollbackRetrying,
GlobalStatus.RollbackRetrying, GlobalStatus.Rollbacking
- **失败：** CommitFailed，RollbackFailed，TimeoutRollbackFailed，CommitRetryTimeout，
RollbackRetryTimeout
- **其他：** Begin，AsyncCommitting，Committed，Rollbacked，Finished

下⽂的 **重试** ，**失败** 状态指上述这些状态

## 1. 释放全局锁：
![图片](https://github.com/apache/incubator-seata/assets/1527893/deb8168a-3185-4c38-baca-46d69dab973a)


## 2. 全局事务操作功能设计：

### 2.1）删除全局事务：
![图片](https://github.com/apache/incubator-seata/assets/1527893/f222c21c-d0a5-4577-8565-79a2d95b0e88)

### 2.2）停⽌提交/回滚重试：
![图片](https://github.com/apache/incubator-seata/assets/1527893/3f6a2477-41d8-4d6e-a5f0-270e80acaa2a)

### 2.3）继续提交/回滚重试：
![图片](https://github.com/apache/incubator-seata/assets/1527893/685427c4-8b18-48b9-942a-f229ac4ab873)

### 2.4）更换状态操作示意图：
![图片](https://github.com/apache/incubator-seata/assets/1527893/e6aa328f-643c-4c20-a35f-1da6a705ebe5)

> 注意：定时任务跳过该全局事务为PhaseTwo_STOP_Retryable的状态即可

### 2.5）发起单次提交/回滚：
![图片](https://github.com/apache/incubator-seata/assets/1527893/deb8168a-3185-4c38-baca-46d69dab973a)

### 2.6）变更状态操作：
![Uploading 图片.png…]()

> 问题：<br>
> 将失败的修改为重试状态：
> - CommitFailed / RollbackFailed ：是否要考虑超时时间问题，因为这期间可能过了很久，修改后会⻢上超时⽽失败
> - 针对TimeoutRollbackFailed / CommitRetryTimeout / RollbackRetryTimeout，有两个做法
>   - 不⽀持修改，直接报错
>   - ⽀持修改，但需要需要传⼊新的超时时间
