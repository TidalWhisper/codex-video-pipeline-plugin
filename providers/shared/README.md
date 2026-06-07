# Providers

这里封装外部执行能力，例如：

- LLM
- 图像生成
- 视频生成
- 音频生成
- 组装工具

provider 的输出必须先归一化，再交还 stage 或 orchestrator。

禁止：

- provider 直接决定是否推进下一 stage
- provider 直接改写业务 handoff
