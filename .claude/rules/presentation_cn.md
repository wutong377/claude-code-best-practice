# Glob: presentation/**

## 委托规则

任何更新、修改或修复演示文稿（`presentation/index.html`）的请求都必须由 `presentation-curator` 代理处理。始终通过 Task 工具将演示文稿相关工作委托给此代理——切勿直接编辑演示文稿。

```
Task(subagent_type="presentation-curator", description="...", prompt="...")
```

## 原因

presentation-curator 代理预加载了三个技能，使其与演示文稿的结构、样式和概念框架保持同步。它还会在每次执行后自我演进，更新自身的技能以防止知识漂移。绕过该代理可能会导致幻灯片编号、层级过渡或样式一致性出现问题。
