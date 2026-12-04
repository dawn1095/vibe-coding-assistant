# 状态机设计指南

## 状态转换表

| 当前状态 | 事件 | 守卫条件 | 动作 | 下一状态 |
|---|---|---|---|---|
| Idle | Start | 配置有效 | 初始化资源 | Running |
| Running | Pause | 可暂停 | 停止调度 | Paused |
| Paused | Resume | 资源可用 | 恢复调度 | Running |
| Running | Stop | 无 | 释放资源 | Stopped |
| Running | Error | 发生不可恢复错误 | 记录错误并清理 | Failed |

以上仅为示例，不可直接套用到实际系统。

## 设计检查
- 是否存在初始状态？
- 每个状态的含义是否互斥且明确？
- 每个事件在不同状态下的行为是否明确？
- 守卫条件是否可计算？
- 转换动作是否可能失败？
- 是否存在重复事件、迟到事件或并发事件？
- 终止状态能否重新启动？
- 状态是否需要持久化？
- 进程崩溃后如何恢复？
- UI 显示状态是否与领域状态一致？

## Mermaid 示例

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Running: Start [config valid]
    Running --> Paused: Pause
    Paused --> Running: Resume
    Running --> Stopped: Stop
    Running --> Failed: Error
    Stopped --> [*]
    Failed --> [*]
```
