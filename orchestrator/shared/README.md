# Orchestrator

这里负责新主线的调度，不负责业务真相。

职责：

- 当前阶段判定
- contract 校验
- 执行调用
- resume / retry / failover
- 状态记录

禁止：

- 跨 stage 偷读业务私有文件
- 直接在调度层修补业务语义
- 用 runtime 代替真实 handoff
