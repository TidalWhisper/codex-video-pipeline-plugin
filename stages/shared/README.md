# Stages

每个 stage 目录都应该独立拥有：

- 自己的实现
- 自己的测试
- 自己依赖的 public contract
- 自己产出的 primary artifact 与 handoff

共同禁止项：

- 越过上一个 stage 直接回读更早 stage 私有文件
- 把展示层文件当成正式输入
- 把 provider 原始状态当成业务真相
