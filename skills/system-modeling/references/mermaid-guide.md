# Mermaid 图表规范与常用语法

## Flowchart

```mermaid
flowchart TD
    A[Start] --> B{Input valid?}
    B -- Yes --> C[Execute]
    B -- No --> D[Show error]
    C --> E[End]
    D --> E
```

## Sequence

```mermaid
sequenceDiagram
    actor User
    participant UI
    participant Service
    User->>UI: Submit
    UI->>Service: execute(request)
    Service-->>UI: result
    UI-->>User: Display result
```

## Class

```mermaid
classDiagram
    class Task {
      +id: string
      +start()
      +stop()
    }
    class Scheduler {
      +schedule(task)
    }
    Scheduler --> Task
```

## ER

```mermaid
erDiagram
    PROJECT ||--o{ REQUIREMENT : contains
    REQUIREMENT ||--o{ TEST_CASE : verified_by
```

## C4

使用 Mermaid C4 语法时，应确认目标渲染器版本支持相应图类型。若目标环境不支持，改用 Flowchart 或 PlantUML，并说明表达上的取舍。
