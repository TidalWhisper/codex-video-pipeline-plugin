# Stage00-Stage09 职责与边界矩阵

| Stage | 角色 | 允许输入 | 必须输出 | 允许依赖 | 明确禁止 |
| --- | --- | --- | --- | --- | --- |
| Stage00 | Intake 与 brief 锁定 | 用户输入、问题集、resume runtime | `project_brief.locked.json`、`stage00_handoff.json` | runtime public 状态 | 依赖后续 stage 文件 |
| Stage01 | 结构化视频剧本 | `stage00_handoff.json` | `script_package.json`、`stage01_handoff.json` | Stage00 public handoff | 直接回读 Stage00 私有过程文件 |
| Stage02 | 结构化分镜脚本 | `stage01_handoff.json` | `storyboard_package.json`、`stage02_handoff.json` | Stage01 public handoff | 越过 Stage01 直接读 Stage00 私有文件 |
| Stage03 | 人物设定与角色约束 | `stage02_handoff.json` | `character_bible.json`、`stage03_handoff.json` | Stage02 public handoff | 自行拼装早期语义来源 |
| Stage04 | 关键帧提示词 | `stage03_handoff.json` | `keyframe_prompt_package.json`、`stage04_handoff.json` | Stage03 public handoff | 直接读取旧式 storyboard、script 私有文件 |
| Stage05 | 关键帧参考图 | `stage04_handoff.json` | `keyframe_image_manifest.json`、`stage05_handoff.json` | Stage04 public handoff、provider 结果 | 通过状态文件回推业务规则 |
| Stage06 | 视频片段 | `stage05_handoff.json` | `clip_manifest.json`、`stage06_handoff.json` | Stage05 public handoff、provider 结果 | 直接读取 Stage04 私有 prompt 中间态 |
| Stage07 | 音频资产 | `stage06_handoff.json` | `audio_manifest.json`、`stage07_handoff.json` | Stage06 public handoff、provider 结果 | 同时跨读 script/storyboard/clip 私有目录 |
| Stage08 | 组装成片 | `stage07_handoff.json` | `assembly_manifest.json`、`stage08_handoff.json` | Stage07 public handoff | 绕过 handoff 直接搜集散落资产 |
| Stage09 | QA 与交付 | `stage08_handoff.json` | `qa_report.json`、`delivery_package_manifest.json` | Stage08 public handoff | 以展示页面状态代替交付真相 |

## 统一 handoff 原则

每个 `stageNN_handoff.json` 都必须满足以下要求：

- 包含下游所需全部公开业务语义
- 不要求下游额外扫描本 stage 私有目录
- 带有 contract 版本号
- 带有 `ready_for_next_stage` 明确值
- 带有当前 stage 的公开 artifact 索引

## 统一状态原则

每个 stage 状态必须清晰表达：

- `not_started`
- `running`
- `blocked`
- `awaiting_review`
- `completed`
- `failed`

状态文件属于 runtime，不等于业务产物，不得被下游当成业务输入替代 handoff。
