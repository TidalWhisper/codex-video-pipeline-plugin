# Stage07 Audio

角色：根据 Stage06 handoff 生成配音、音效、音乐等音频资产。

必须读取：

- `stage06_handoff.json`
- provider 归一化结果

必须输出：

- `audio_manifest.json`
- `stage07_handoff.json`

禁止：

- 同时跨读 script、storyboard、clip 私有目录
