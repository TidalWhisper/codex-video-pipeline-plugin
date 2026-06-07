# Codex Video Pipeline Plugin

这是一个全新起建的干净插件骨架，用来承接 Stage00 到 Stage09 的模块化重构。

它的目标不是在旧 `codex-video-intake-plugin` 上继续修补，而是把旧插件只作为参考来源，把真正的未来主线放到这一套新架构里。

## 当前定位

- 这是重构底座，不是旧逻辑复制品。
- 这里先固化目录、阶段边界、contract 约束、实施路线。
- 后续每个 stage 都要按 contract 迁移，不允许再恢复成跨阶段偷读。

## 核心原则

- 每个 stage 只拥有自己的输入 contract、输出 contract、内部实现。
- 下游只允许读取上一个 stage 的公开 handoff，以及公共 runtime 状态。
- `runtime/` 只表达调度与运行事实，不承载业务真相。
- `providers/` 只负责执行，不负责决定业务语义。
- `creator` 类展示产物以后只能读 runtime，不能反向驱动业务。

## 目录说明

- 所有顶层分类目录都采用同一规则：
  - `shared/` 放跨阶段公共规则
  - `stage00_intake` 到 `stage09_delivery` 放该分类下的 stage 专属内容
- `docs/`: `shared/` 放总规范，`stageXX/` 放各 stage 技术文档。
- `contracts/`: 每个 stage 一个独立 contract 目录。
- `stages/`: 每个 stage 一个独立实现目录。
- `orchestrator/`: `shared/` 放总调度规则，`stageXX/` 放阶段调度逻辑。
- `runtime/`: `shared/` 放公共状态模型，`stageXX/` 放阶段状态定义。
- `providers/`: `shared/` 放公共 provider 适配层，`stageXX/` 放阶段专属 provider 封装。
- `scripts/`: `shared/` 放公共辅助脚本，`stageXX/` 放阶段辅助脚本。
- `tests/`: `shared/` 放公共测试约束，`stageXX/` 放阶段测试。

## 下一步默认顺序

1. 先冻结 Stage00 到 Stage09 的职责和边界。
2. 先实现 contract 校验和 orchestrator 最小闭环。
3. 优先迁移 Stage00、Stage01、Stage02。
4. 再迁移人物、提示词、参考图主链。
5. 最后迁移视频、音频、组装、交付。
