# 跨模型（Claude Code + Codex）工作流

基于 [claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) 和 [codex-cli-best-practice](https://github.com/shanraisshan/codex-cli-best-practice)

## 工作流

```
┌─────────────────────────────────────────────────────────────────────────┐
│              跨模型 CLAUDE CODE + CODEX 工作流                           │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  第一步：规划                                           Claude Code      │
│  ───────────                                           Opus 4.6         │
│  在终端 1 中以规划模式打开 Claude Code。                 规划模式        │
│  Claude 通过 AskUserQuestion 与你进行访谈。                              │
│  生成带有测试关卡的阶段性计划。                                          │
│                                                                         │
│  输出：plans/{feature-name}.md                                          │
│                                                                         │
│                              ▼                                          │
│                                                                         │
│  第二步：QA 审查                                        Codex CLI        │
│  ─────────────                                          GPT-5.4          │
│  在另一个终端（终端 2）中打开 Codex CLI。                                 │
│  Codex 根据实际代码库审查计划。                                          │
│  插入带有"Codex 发现"标题的中间阶段（"阶段 2.5"）。                       │
│  添加到计划中——绝不重写原始阶段。                                        │
│                                                                         │
│  输出：plans/{feature-name}.md（已更新）                                 │
│                                                                         │
│                              ▼                                          │
│                                                                         │
│  第三步：实施                                           Claude Code      │
│  ───────────                                           Opus 4.6         │
│  启动新的 Claude Code 会话（终端 1）。                                   │
│  你按阶段实施                                                            │
│  每个阶段都有测试关卡。                                                   │
│                                                                         │
│                              ▼                                          │
│                                                                         │
│  第四步：验证                                           Codex CLI        │
│  ───────────                                            GPT-5.4          │
│  启动新的 Codex CLI 会话（终端 2）。                                     │
│  Codex 根据计划验证实施结果。                                            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

## 生产环境中跨模型工作流的实际效果

![跨模型工作流](assets/cross-model-workflow.png)

*最后更新：2026-03-06*
