# VCEA 追踪与变更管理规范

## 1. 推荐 ID

按项目规模选择，不强制全部采用：

- `REQ-###`：需求
- `UC-###`：用例 / 用户场景
- `BR-###`：业务规则
- `NFR-###`：非功能需求
- `DES-###`：设计元素
- `ADR-###`：架构决策
- `API-###`：接口
- `DATA-###`：数据实体或数据规则
- `TASK-###`：开发任务
- `TEST-###`：测试用例
- `BUG-###`：缺陷

ID 在项目范围内保持稳定，不因标题修改而改变；废弃 ID 不重新分配。

## 2. 追踪链

建议建立：

`REQ → DES / ADR / API / DATA → TASK → Code Change → TEST → Result`

不是所有项目都需要维护完整矩阵。优先为核心流程、关键质量属性、外部接口和高风险功能建立追踪关系。

## 3. 变更流程

1. 记录变更提出者、时间、原因和目标。
2. 标明变更类型：需求、设计、接口、数据、实现、测试或范围。
3. 分析受影响的需求、文档、模块、接口、任务和测试。
4. 识别兼容性、迁移、安全、性能和交付风险。
5. 给出方案、代价和建议。
6. 需要用户决策的事项先请求确认。
7. 确认后更新权威文档和关联记录。
8. 验证文档、代码和测试的一致性。

## 4. 追踪矩阵示例

| Requirement | Design | Task | Test | Status |
|---|---|---|---|---|
| REQ-001 | DES-002 | TASK-003 | TEST-001, TEST-002 | In progress |

## 5. 状态建议

需求：Draft / Under Review / Confirmed / Implemented / Verified / Deprecated

任务：Todo / In Progress / Blocked / Review / Done / Cancelled

测试：Not Run / Pass / Fail / Blocked / Not Applicable

状态名称可按团队工具调整，但必须定义含义。
