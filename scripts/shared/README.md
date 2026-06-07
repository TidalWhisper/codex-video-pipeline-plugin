# Scripts

这里未来只放辅助脚本，不放业务真相。

允许的脚本类型：

- contract 校验
- 目录初始化
- 迁移辅助
- 测试与 smoke 验证

不允许的脚本类型：

- 私自跨 stage 读取旧产物来补业务语义
- 绕过 orchestrator 直接改 runtime 真相
- 在脚本里硬编码新的业务边界
