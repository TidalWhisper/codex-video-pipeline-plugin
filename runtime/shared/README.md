# Runtime

这里保存运行时事实，不保存业务真相。

建议内容：

- 项目当前阶段
- 每个 stage 的状态
- 审计轨迹
- 恢复点
- 对展示层开放的公共索引

禁止：

- 把 runtime 变成业务字段大仓库
- 让下游 stage 通过 runtime 绕过 handoff
