# 模块化视频主线重构技术规范

## 1. 目标

本插件用于重建 Stage00 到 Stage09 的视频生产主线，目标是把旧插件中的高耦合流水线，改造成基于 contract 的模块化架构。

本次重构的核心不是换目录，而是重新定义：

- 每个 stage 的角色
- 每个 stage 的输入输出
- stage 之间唯一允许的交接方式
- orchestrator、runtime、provider 的边界

## 2. 明确不做什么

- 不在本插件中复制旧插件整套逻辑再慢慢删。
- 不把旧插件的隐式字段依赖继续带过来。
- 不允许 creator 展示层继续反向驱动业务层。
- 不允许某个 stage 越过 handoff 去读取更早 stage 的私有数据。

## 3. 总体架构

新插件采用五层结构：

1. `contracts/`
   采用 `shared/ + stage00...stage09/` 结构。任何 stage 的公共输入输出都必须先在对应 stage 目录落盘。

2. `stages/`
   采用 `shared/ + stage00...stage09/` 结构。每个 stage 只负责自己的业务转换，只消费允许的 contract，只产出自己的公开 handoff。

3. `orchestrator/`
   采用 `shared/ + stage00...stage09/` 结构。只负责调度、恢复、重试、阶段切换，不拼业务语义，不直接做 provider 细节。

4. `runtime/`
   采用 `shared/ + stage00...stage09/` 结构。只负责保存运行时状态、索引、审计、creator 展示聚合，不保存业务真相。

5. `providers/`
   采用 `shared/ + stage00...stage09/` 结构。只负责 LLM、图像、视频、音频等执行适配，不拥有 stage 规则定义权。

## 4. 标准 stage contract 约束

每个 stage 必须至少拥有三类公开产物：

1. `primary artifact`
   该 stage 的核心产物。

2. `stage handoff`
   交给下一个 stage 的标准化公开交接包。

3. `stage status`
   写入 runtime 的阶段状态文件，只表达运行事实，不表达业务真相。

建议统一路径约定：

- `artifacts/stageNN/<primary>.json`
- `artifacts/stageNN/stageNN_handoff.json`
- `runtime/stages/stageNN/status.json`

当前骨架中的契约文件目录约定为：

- `contracts/stage00_intake/`
- `contracts/stage01_script/`
- `contracts/stage02_storyboard/`
- `contracts/stage03_character_bible/`
- `contracts/stage04_keyframe_prompts/`
- `contracts/stage05_keyframe_images/`
- `contracts/stage06_video_clips/`
- `contracts/stage07_audio/`
- `contracts/stage08_assembly/`
- `contracts/stage09_delivery/`

## 5. stage 之间允许的依赖

下游 stage 只允许读取以下两类输入：

1. 上一个 stage 的公开 handoff
2. runtime 中明确声明为 public 的运行状态

不允许读取：

- 更早 stage 的私有 artifact
- 其他 stage 的临时中间文件
- creator 页面渲染产物
- provider 执行目录里的原始内部状态

如果某个 stage 需要更早的业务语义，必须由上一个 stage 在 handoff 中显式传递，而不是自己回头找。

## 6. runtime 规则

`runtime/` 只能保存以下内容：

- 当前阶段
- 阶段状态
- 恢复点
- 审计日志
- 对外展示所需的聚合索引

`runtime` 不应该成为业务真相仓库。业务真相只能存在于各 stage 的正式 artifact 与 handoff 中。

## 7. orchestrator 规则

orchestrator 负责：

- 判断当前项目应该运行到哪个 stage
- 检查上游 handoff 是否满足 contract
- 触发 stage 执行
- 记录成功、失败、阻塞、待确认状态
- 提供 resume、retry、rollback 策略入口

orchestrator 不负责：

- 直接拼 prompt 业务内容
- 私自修补缺失业务字段
- 偷读多个 stage 产物做隐藏兜底

## 8. provider 规则

provider 模块负责：

- 请求构造
- 参数适配
- 结果归一
- 错误分类
- 重试建议

provider 模块不负责：

- 决定 stage 是否可进入下一步
- 修改 handoff 的业务语义
- 直接写 runtime 真相

## 9. Stage00 到 Stage09 的职责重划分

- `Stage00`: 项目 intake 与锁定 brief
- `Stage01`: 生成结构化视频剧本
- `Stage02`: 生成结构化分镜脚本
- `Stage03`: 生成人物设定与角色约束
- `Stage04`: 生成关键帧提示词与镜头图像需求
- `Stage05`: 生成关键帧参考图
- `Stage06`: 生成视频片段
- `Stage07`: 生成配音、音效、音乐等音频资产
- `Stage08`: 组装粗剪与正式成片
- `Stage09`: QA、交付、发布包整理

## 10. 实施顺序

推荐固定顺序如下：

1. 先冻结 contract
2. 再做 orchestrator 最小闭环
3. 先实现 Stage00 到 Stage02
4. 再实现 Stage03 到 Stage05
5. 最后实现 Stage06 到 Stage09

## 11. 迁移策略

旧插件现在只承担三种角色：

1. 参考实现
2. 数据样本来源
3. 回归比对基线

不允许把旧插件里的调度主线、状态聚合主线、creator 反向依赖主线整段搬进来。

## 12. 完成定义

一个 stage 的模块化迁移完成，至少满足以下条件：

- 对应 contract 已落盘
- stage 只依赖允许输入
- handoff 可被下一 stage 独立消费
- runtime 只记录状态，不记录业务真相
- contract 测试通过
- orchestrator smoke 验证通过
