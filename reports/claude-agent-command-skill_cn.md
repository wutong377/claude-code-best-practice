# Agent、Command 和 Skill —— 何时使用哪个

Claude Code 中三种扩展机制的比较：子代理（Subagent）、命令（Command）和技能（Skill）。

<table width="100%">
<tr>
<td><a href="../">← 返回 Claude Code 最佳实践</a></td>
<td align="right"><img src="../!/claude-jumping.svg" alt="Claude" width="60" /></td>
</tr>
</table>

![斜杠菜单显示 time-skill、time-command 和 time-agent](assets/agent-command-skill-1.jpg)

---

## 一览表

| | Agent（代理） | Command（命令） | Skill（技能） |
|---|---|---|---|
| **位置** | `.claude/agents/<name>.md` | `.claude/commands/<name>.md` | `.claude/skills/<name>/SKILL.md` |
| **上下文** | 独立的子代理进程 | 内联（主对话） | 内联（主对话） |
| **用户可调用** | 无 `/` 菜单 — 由 Claude 或通过 Agent 工具调用 | 是 — `/command-name` | 是 — `/skill-name`（除非设置 `user-invocable: false`） |
| **Claude 自动调用** | 是 — 通过 `description` 字段 | 否 | 是 — 通过 `description` 字段（除非设置 `disable-model-invocation: true`） |
| **接受参数** | 通过 `prompt` 参数 | `$ARGUMENTS`、`$0`、`$1` | `$ARGUMENTS`、`$0`、`$1` |
| **动态上下文注入** | 否 | 是 — `` !`command` `` | 是 — `` !`command` `` |
| **独立上下文窗口** | 是 — 隔离的 | 否 — 共享主上下文 | 否 — 共享主上下文（除非设置 `context: fork`） |
| **模型覆盖** | `model:` frontmatter | `model:` frontmatter | `model:` frontmatter |
| **工具限制** | `tools:` / `disallowedTools:` | `allowed-tools:` | `allowed-tools:` |
| **钩子** | `hooks:` frontmatter | — | `hooks:` frontmatter |
| **记忆** | `memory:` frontmatter（user/project/local） | — | — |
| **可预加载技能** | 是 — `skills:` frontmatter | — | — |
| **MCP 服务器** | `mcpServers:` frontmatter | — | — |

---

## 何时使用各个机制

### 使用 Agent 当：

- 任务是**自主且多步骤的** — 代理需要探索、决策和行动，无需持续指导
- 你需要**上下文隔离** — 工作内容不应污染主对话窗口
- 代理需要跨会话的**持久记忆**（例如：学习模式的代码审查器）
- 你想通过技能**预加载领域知识**，而不杂乱主上下文
- 任务适合**在后台运行**或**在 git worktree 中运行**
- 你需要**工具限制**或**不同的权限模式**（如 `acceptEdits`、`plan`）

**示例**：`weather-agent` — 使用预加载的 `weather-fetcher` 技能自主获取天气数据，在独立的上下文中运行，工具受限。

### 使用 Command 当：

- 你需要**用户发起的入口点** — 用户明确触发的工作流
- 工作流涉及**编排**其他代理或技能
- 你想**保持上下文精简** — 命令内容在用户触发前不会注入到会话上下文中

**示例**：`weather-orchestrator` — 用户触发它，它询问摄氏/华氏偏好，调用代理，然后调用 SVG 技能。

### 使用 Skill 当：

- 你希望 **Claude 根据用户意图自动调用** — 技能描述会被注入到会话上下文中进行语义匹配
- 任务是**可复用的过程**，可从多个地方调用（命令、代理或 Claude 本身）
- 你需要**代理预加载** — 在启动时将领域知识嵌入特定代理

**示例**：`weather-svg-creator` — 当用户请求天气卡片时，Claude 自动调用它；也可从命令中调用。

---

## Command → Agent → Skill 架构

本仓库展示了一种分层编排模式：

```
用户触发 /command（命令）
    ↓
Command 编排工作流
    ↓
Command 调用 Agent（独立上下文，自主）
    ↓
Agent 使用预加载的 Skill（领域知识）
    ↓
Command 调用 Skill（内联，用于生成输出）
```

**具体示例** — 天气系统：

```
/weather-orchestrator（command — 入口点，询问摄氏/华氏）
    ↓
weather-agent（agent — 自主获取温度）
    ├── weather-fetcher（agent skill — 预加载的 API 指令）
    ↓
weather-svg-creator（skill — 内联创建 SVG）
```

---

## Frontmatter 对比

### Agent Frontmatter

```yaml
---
name: my-agent
description: 当...时主动使用此代理
tools: Read, Write, Edit, Bash
model: sonnet
maxTurns: 10
permissionMode: acceptEdits
memory: user
skills:
  - my-skill
---
```

### Command Frontmatter

```yaml
---
description: 执行一些有用的操作
argument-hint: [issue-number]
allowed-tools: Read, Edit, Bash(gh *)
model: sonnet
---
```

### Skill Frontmatter

```yaml
---
name: my-skill
description: 当用户请求...时执行
argument-hint: [file-path]
disable-model-invocation: false
user-invocable: true
allowed-tools: Read, Grep, Glob
model: sonnet
context: fork
agent: general-purpose
---
```

---

## 关键区别

### 自动调用

| 机制 | Claude 可自动调用？ | 如何阻止 |
|-----|-------------------|---------|
| Agent | 是 — 通过 `description`（使用 "PROACTIVELY" 来鼓励调用） | 移除或弱化描述 |
| Command | 否 — 始终通过 `/` 由用户发起 | 不适用 |
| Skill | 是 — 通过 `description` | 设置 `disable-model-invocation: true` |

### `/` 菜单中的可见性

| 机制 | 出现在 `/` 菜单中？ | 如何隐藏 |
|-----|-------------------|---------|
| Agent | 否 | 不适用 |
| Command | 是 — 始终显示 | 无法隐藏 |
| Skill | 是 — 默认显示 | 设置 `user-invocable: false` |

### 上下文隔离

| 机制 | 在独立上下文中运行？ | 如何配置 |
|-----|-------------------|---------|
| Agent | 始终 | 内置行为 |
| Command | 从不 | 不适用 |
| Skill | 可选 | 设置 `context: fork` |

---

## 实战示例：「现在几点了？」

本仓库为同一任务定义了全部三种机制 —— 以 PKT 显示当前时间。当用户输入 **「现在几点了？」** 且未明确调用任何 `/` 命令时，会发生以下情况：

| 机制 | 会触发吗？ | 原因 |
|-----|----------|------|
| `time-command` | 否 | 命令**从不被自动调用**。用户需要明确输入 `/time-command` 才能运行。命令没有自动发现路径 —— 它们严格由用户发起。 |
| `time-agent` | **是**（可能） | 代理的 `description` 写着 *「Use this agent to display the current time in Pakistan Standard Time」*。Claude 将其与用户意图匹配，可能通过 Agent 工具生成它。然而，代理在**独立的上下文窗口**中运行，对于这个简单任务来说开销过大。 |
| `time-skill` | **是**（最可能） | 技能的 `description` 写着 *「Display the current time in Pakistan Standard Time (PKT, UTC+5). Use when the user asks for the current time, Pakistan time, or PKT.」*。Claude 匹配并通过 Skill 工具调用它。由于它**内联运行**且无上下文开销，是最高效的匹配。 |

### 解析顺序

当多个机制匹配同一意图时，Claude 偏好满足请求的**最轻量选项**：

```
1. Skill（内联，无上下文开销）     ← 首选
2. Agent（独立上下文，自主）       ← 当 skill 不可用或任务复杂时使用
3. Command（从不 — 需要明确的 /）  ← 仅当用户输入 /time-command 时
```

### 如果技能设置了 `disable-model-invocation: true` 会怎样？

那么 Claude **无法**自动调用该技能。代理成为唯一可自动调用的选项，因此 Claude 会改为生成 `time-agent` —— 代价是为一个单行 bash 命令创建独立的上下文窗口。

### 如果技能和代理都禁用了自动调用会怎样？

那么**没有任何机制会自动触发**。Claude 会回退到自身的一般知识，可能直接运行 `TZ='Asia/Karachi' date` —— 不涉及任何扩展机制。用户需要明确输入 `/time-command` 或 `/time-skill` 来使用它们。

![当用户询问「现在几点了？」时 Claude 自动调用 time-skill](assets/agent-command-skill-2.png)

---

## 参考资料

- [Claude Code Skills — 文档](https://code.claude.com/docs/en/skills)
- [Claude Code Sub-agents — 文档](https://code.claude.com/docs/en/sub-agents)
- [Claude Code Slash Commands — 文档](https://code.claude.com/docs/en/slash-commands)
- [Skills 最佳实践](../best-practice/claude-skills.md)
- [Commands 最佳实践](../best-practice/claude-commands.md)
- [Sub-agents 最佳实践](../best-practice/claude-subagents.md)
