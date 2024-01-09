# 控制台操作事务功能设计

## 1. 全局事务操作功能设计：

### 1.1）删除全局锁：
![图片](https://github.com/apache/incubator-seata/assets/1527893/ccd20fc0-7def-41f4-b366-7b443a44e273)

### 1.2）停⽌提交/回滚重试：
![图片](https://github.com/apache/incubator-seata/assets/1527893/de7d531e-228c-4038-a64a-0d2c7cf58877)

### 1.3）继续提交/回滚重试：
![图片](https://github.com/apache/incubator-seata/assets/1527893/53086dfa-1db8-48a4-8ec6-d9d097bc2611)

### 1.4）更换状态操作示意图：
![图片](https://github.com/apache/incubator-seata/assets/1527893/9d852dcb-97e6-42bb-9a2d-ff5b340265cb)

> 注意：定时任务跳过该全局事务为PhaseTwo_STOP_Retryable的状态即可

### 1.5）发起单次提交/回滚：
![图片](https://github.com/apache/incubator-seata/assets/1527893/e6aa328f-643c-4c20-a35f-1da6a705ebe5)

