# 项目文档目录建议

按需裁剪，不强制创建全部文件。

```text
docs/
├── project/
│   ├── overview.md
│   └── scope.md
├── requirements/
│   ├── requirement-analysis.md
│   ├── PRD.md
│   └── SRS.md
├── design/
│   ├── architecture.md
│   ├── module-design.md
│   ├── workflow.md
│   ├── state-machine.md
│   └── data-model.md
├── decisions/
│   └── ADR-001.md
├── development/
│   └── implementation-plan.md
└── testing/
    └── test-plan.md
```

小型项目可以合并为少数几个文档。只有当内容有独立读者、独立变更频率或明显复杂度时，才拆分文件。
