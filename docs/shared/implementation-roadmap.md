# 模块化重构实施路线

## Phase 0: 骨架冻结

交付物：

- 新插件目录
- plugin manifest
- 技术规范文档
- stage contract stub
- stage 模块骨架

完成标准：

- 插件校验通过
- 目录职责清晰
- 后续开发基线稳定

## Phase 1: contract 与 runtime 基础设施

交付物：

- contract loader
- contract validator
- runtime 状态模型
- 统一 artifact 路径规范

完成标准：

- 所有 stage contract 可被程序加载校验
- runtime 状态结构固定

## Phase 2: orchestrator 最小闭环

交付物：

- 项目初始化
- stage 调度入口
- resume / retry / fail 处理
- 状态落盘

完成标准：

- 空项目可从 Stage00 启动到 Stage02
- 出错时能准确定位在哪个 stage 被阻塞

## Phase 3: Stage00 到 Stage02

交付物：

- intake 主线
- script 主线
- storyboard 主线

完成标准：

- Stage02 只消费 `stage01_handoff.json`
- 不再依赖旧插件里的多源隐式语义读取

## Phase 4: Stage03 到 Stage05

交付物：

- character bible
- keyframe prompts
- keyframe images

完成标准：

- 角色信息、画面需求、参考图生成主线全部改成 handoff 驱动
- provider 结果统一通过 manifest 回写

## Phase 5: Stage06 到 Stage09

交付物：

- video clips
- audio assets
- assembly
- qa and delivery

完成标准：

- 下游不再跨读早期 stage 私有语义
- 交付链条全部基于 handoff 和 manifest

## Phase 6: 迁移对照与旧插件退场

交付物：

- 与旧插件的结果对照样本
- 差异分析
- 旧插件可废弃范围清单

完成标准：

- 新插件具备替代旧主线的能力
- 旧插件仅保留参考价值，不再继续承载未来架构
