---
name: video-pipeline
description: 使用新的 Stage00-Stage09 模块化视频流水线骨架进行设计、实现和迁移，严格遵守按 stage 分层的 contract、runtime 只读边界、provider 执行隔离和逐阶段重构路线。
---

# Video Pipeline

## 使用原则

- 先读 `docs/shared/technical-development-spec.md`。
- 再读 `docs/shared/stage-boundary-matrix.md`。
- 实现任何 stage 前，先对照对应 `contracts/stageXX_*/stageNN-*.contract.json`。
- 不要把旧插件里的跨阶段私有读取方式搬进来。

## 执行顺序

1. 明确本次修改属于哪个 stage 或哪层基础设施。
2. 检查是否会破坏 handoff contract。
3. 若 contract 需要升级，先改 contract 与文档，再改实现。
4. 优先补 contract 测试与 orchestrator 验证，再补业务代码。

## 强制边界

- `stages/` 不得直接依赖非相邻 stage 的私有文件。
- `runtime/` 只能保存状态、审计、索引、恢复信息。
- `providers/` 只能做执行器，不能注入业务决策。
- `docs/` 是当前插件的实施依据，后续改造必须同步维护。
