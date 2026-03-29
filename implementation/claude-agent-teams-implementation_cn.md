# Agent Teams 实现

![最后更新](https://img.shields.io/badge/Last_Updated-Mar_12%2C_2026-white?style=flat&labelColor=555)

<table width="100%">
<tr>
<td><a href="../">← 返回 Claude Code 最佳实践</a></td>
<td align="right"><img src="../!/claude-jumping.svg" alt="Claude" width="60" /></td>
</tr>
</table>

---

<a href="#time-orchestration"><img src="../!/tags/implemented-hd.svg" alt="已实现"></a>

<p align="center">
  <img src="assets/impl-agent-teams.png" alt="Agent Teams 实战演示 — tmux 分屏模式" width="100%">
</p>

Agent Teams 可以启动**多个独立的 Claude Code 会话**，这些会话通过共享任务列表进行协调。与子智能体（subagents，即单个会话内的隔离上下文分支）不同，每个团队成员都拥有自己完整的上下文窗口，并自动加载 CLAUDE.md、MCP 服务器和技能。

---

## ![如何使用](../!/tags/how-to-use.svg)

时间编排工作流完全由 agent team 构建。运行完成的产品：

```bash
cd agent-teams
claude
/time-orchestrator
```

这会调用 **命令 → 智能体 → 技能** 流水线：智能体获取迪拜的当前时间，技能将 SVG 时间卡片渲染到 `agent-teams/output/dubai-time.svg`。

---

## ![如何实现](../!/tags/how-to-implement.svg)

你可以使用 agent teams 创建天气编排工作流的副本 —— 在这个示例中，时间编排工作流完全由 agent team 构建。

### 1. 安装 [iTerm2](https://iterm2.com/) 和 tmux

```bash
brew install --cask iterm2
brew install tmux
```

### 2. 启动 iTerm2 → tmux → Claude

```bash
tmux new -s dev
CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1 claude
```

### 3. 使用团队结构提示词

<a id="time-orchestration"></a>

将此提示词粘贴到 Claude 中，以使用 agent teams 引导完整的时间编排器工作流：

主提示词：**[agent-teams-prompt.md](../agent-teams/agent-teams-prompt.md)**

### 团队协调流程

```
┌──────────────────────────────────────────────────────────────┐
│                         负责人（你）                           │
│          "创建一个 agent team 来构建时间编排工作流"              │
└──────────────────────────┬───────────────────────────────────┘
                           │ 生成团队（全部并行）
              ┌────────────┼────────────┐
              ▼            ▼            ▼
   ┌────────────────┐ ┌──────────┐ ┌──────────────┐
   │ 命令           │ │ 智能体    │ │ 技能         │
   │ 架构师         │ │ 工程师    │ │ 设计师       │
   │                │ │          │ │              │
   │ agent-teams/   │ │ agent-   │ │ agent-teams/ │
   │ .claude/       │ │ teams/   │ │ .claude/     │
   │ commands/      │ │ .claude/ │ │ skills/      │
   │ time-          │ │ agents/  │ │ time-svg-    │
   │ orchestrator.md│ │ time-    │ │ creator/     │
   │                │ │ agent.md │ │              │
   └───────┬────────┘ └────┬─────┘ └──────┬───────┘
           │               │              │
           ▼               ▼              ▼
   ┌──────────────────────────────────────────────────┐
   │            共享任务列表                           │
   │  ☐ 约定数据契约: {time, tz, formatted}           │
   │  ☐ 命令使用 Agent 工具（不是 bash）              │
   │  ☐ 智能体预加载 time-fetcher 技能                │
   │  ☐ 技能从上下文读取时间（不重复获取）             │
   │  ☐ 所有文件位于 agent-teams/.claude/ 内          │
   └──────────────────────────────────────────────────┘
                       │
                       ▼
          ┌──────────────────────────────┐
          │  cd agent-teams && claude    │
          │    /time-orchestrator        │
          │   命令 → 智能体 → 技能       │
          └──────────────────────────────┘
```
