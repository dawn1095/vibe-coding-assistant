# EARS 需求表达指南

## 模式

| 类型 | 模板 | 适用情况 |
|---|---|---|
| Ubiquitous | The system shall ... | 始终成立的系统约束 |
| Event-driven | When [event], the system shall ... | 事件触发行为 |
| Unwanted | If [unwanted condition], then the system shall ... | 异常、故障和错误条件 |
| State-driven | While [state], the system shall ... | 特定状态下行为 |
| Optional | Where [feature], the system shall ... | 可选能力启用时行为 |

## 示例

- REQ-001：当用户启动发送任务时，系统应按已配置的周期发送指定报文。
- REQ-002：如果发送通道不可用，系统应停止该任务并向用户显示可诊断的错误信息。
- REQ-003：当任务处于 Paused 状态时，系统不得继续调度新的发送操作。

## 检查
- 触发条件是否唯一且明确？
- 系统行为是否可观察？
- 结果是否可测试？
- 是否包含多个独立要求？
- 是否遗漏异常处理？
- 是否需要定义时序、优先级或并发语义？
