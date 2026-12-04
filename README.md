# Vibe Coding Engineering Assistant (VCEA)

VCEA 是面向 Vibe Coding 的通用软件需求分析与工程设计 Skill 体系。它帮助用户把自然语言想法转化为经过澄清的需求、系统模型、架构方案、技术文档、开发任务、实现变更和测试证据。

## 体系组成

- `vibe-coding-assistant`：主控与工作流编排
- `requirement-discovery`：需求探索与分析
- `requirements-specification`：需求规格与验收标准
- `system-modeling`：流程图、时序图、状态机、UML 与数据模型
- `architecture-design`：软件架构与技术决策
- `technical-documentation`：文档结构、质量和维护
- `development-planning`：开发任务拆解与实施计划
- `implementation-support`：研发实施协作、变更影响和代码审查
- `verification-testing`：测试设计、验证和质量报告

每个目录均为独立 Agent Skill，符合常见 Agent Skills 的 `SKILL.md` + `references/` 组织方式。主控 Skill 负责路由；专项 Skill 也可以单独使用。

## 安装

将需要的 Skill 目录复制到所使用 Agent 支持的 Skills 目录。若 Agent 支持项目级 Skills，优先将本套 Skill 放入项目或团队约定的 Skills 目录；若只支持用户级 Skills，则安装到用户级目录。

不同 Agent 对 Skills 的发现路径、调用方式和引用文件加载机制可能不同，请以对应 Agent 的文档为准。VCEA 不假设某个 Agent 一定支持 Skill 嵌套调用。

## 使用方式

可以直接向主控助手提出自然语言请求，例如：

- “我有一个想法，先帮我梳理需求，不要急着写 PRD。”
- “分析这个功能的状态和转换条件，输出状态机图。”
- “检查现有架构，找出模块耦合问题并提出改进方案。”
- “根据已经确认的需求拆分开发任务，并给每个任务写验收条件。”
- “对照需求、设计和代码，分析本次修改的影响范围。”

也可以直接调用专项 Skill 完成单项任务。

## 设计原则

1. 理解优先于生成。
2. 用户确认优先于推测。
3. 复杂度与方案匹配，避免过度设计。
4. 需求、设计、实现和测试保持可追踪。
5. 文档是项目事实的持久化载体，不以对话历史代替项目资料。
6. 任何外部工具操作都必须遵守用户授权、工具权限和平台能力边界。
7. 不声称已经执行未实际执行的代码、测试、提交或外部操作。

## 目录

```text
VCEA/
├── README.md
├── shared/
│   ├── terminology.md
│   ├── quality-standards.md
│   ├── traceability.md
│   └── templates/
└── skills/
    ├── vibe-coding-assistant/
    ├── requirement-discovery/
    ├── requirements-specification/
    ├── system-modeling/
    ├── architecture-design/
    ├── technical-documentation/
    ├── development-planning/
    ├── implementation-support/
    └── verification-testing/
```
