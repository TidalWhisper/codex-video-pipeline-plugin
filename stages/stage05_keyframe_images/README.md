# Stage05 Keyframe Images

角色：根据 Stage04 handoff 生成关键帧参考图，并统一整理结果 manifest。

必须读取：

- `stage04_handoff.json`
- provider 归一化结果

必须输出：

- `keyframe_image_manifest.json`
- `stage05_handoff.json`

禁止：

- 通过状态侧信道反推业务语义
