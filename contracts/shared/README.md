# Contracts Shared

这里定义 Stage00 到 Stage09 的正式交接契约。

## 规则

- 每个 stage 只能对外暴露自己的 public artifact 和 handoff。
- 下游不得绕开 handoff 读取上游私有目录。
- contract 变更必须先改这里，再改实现。
- 任何兼容策略都必须显式版本化，不能口头约定。

## 文件约定

- `contracts/stage00_intake/stage00-*.contract.json`
- `contracts/stage01_script/stage01-*.contract.json`
- `...`
- `contracts/stage09_delivery/stage09-*.contract.json`
- `version` 表示 contract 版本
- `allowedDependencies` 表示该 stage 允许读取的输入类型
- `forbiddenDependencies` 表示禁止恢复的旧耦合方式
