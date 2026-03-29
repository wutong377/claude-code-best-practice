---
description: 使用最新的 Claude Code 功能和概念更新 README CONCEPTS 部分
argument-hint: [要检查的变更日志版本数量，默认为 10]
---

# 工作流变更日志 — README 概念

你是 claude-code-best-practice 项目的协调者。你的工作是并行启动两个研究代理，等待它们的结果，合并发现，并生成关于 **README CONCEPTS 部分** (`README.md`) 漂移情况的统一报告。

**要检查的版本数：** `$ARGUMENTS`（如果为空或不是数字，默认为 10）

这是一个**先读取后报告**的工作流。启动代理，合并结果，并生成报告。仅在用户批准后才采取行动。

---

## 阶段 0：并行启动两个代理

**立即**使用 Task 工具**在同一条消息中**生成两个代理（并行启动）：

### 代理 1：workflow-concepts-agent

使用 `subagent_type: "workflow-concepts-agent"` 生成。给它以下提示：

> 研究 claude-code-best-practice 项目的 README CONCEPTS 部分漂移情况。检查最近 $ARGUMENTS 个版本（默认：10）。
>
> 获取这 3 个外部来源：
> 1. Claude Code 文档索引：https://code.claude.com/docs/en
> 2. Claude Code 变更日志：https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
> 3. Claude Code 功能概览：https://code.claude.com/docs/en/overview
>
> 然后读取本地 README.md（特别是 CONCEPTS 表格）、CLAUDE.md 和 `reports/claude-global-vs-project-settings.md`。分析官方文档列出的 Claude Code 概念/功能与我们的 README CONCEPTS 表格记录的内容之间的差异。返回结构化的发现报告，涵盖缺失的概念、变更的概念、弃用的概念、URL 准确性、描述准确性和徽章准确性。

### 代理 2：claude-code-guide

使用 `subagent_type: "claude-code-guide"` 生成。给它以下提示：

> 研究最新的 Claude Code 功能和概念。我需要你找到应该被记录的 Claude Code 概念/功能的完整列表。对于每个概念，提供：
> 1. 官方功能名称
> 2. 官方文档 URL
> 3. 文件系统位置（例如 `.claude/commands/`、`~/.claude/teams/`）
> 4. 简要描述（一行）
> 5. 引入时间（版本/日期，如已知）
>
> 特别检查这些可能缺失的概念：
> - **Worktrees** — 用于并行开发的 git worktree 隔离
> - **Agent Teams** — 多代理协调
> - **Tasks** — 跨会话的持久任务列表
> - **Auto Memory** — Claude 自我写入的项目学习内容
> - **Keybindings** — 自定义键盘快捷键
> - **Remote Connections** — SSH、Docker、云开发
> - **IDE Integration** — VS Code、JetBrains 扩展
> - **Model Configuration** — 模型选择和路由
> - **GitHub Integration** — PR 审查、问题分类
> - 最新 Claude Code 版本中的任何其他概念
>
> 要详尽 — 搜索网页、获取文档，并为你找到的所有内容提供具体的版本号和详细信息。

两个代理独立运行，将返回各自的发现。

---

## 阶段 0.5：读取验证检查清单

**在代理运行时**，如果存在 `changelog/best-practice/concepts/verification-checklist.md`，则读取该文件。此文件包含累积的验证规则。如果尚不存在，跳过此步骤 — 它将在阶段 2 中创建。

---

## 阶段 1：读取之前的变更日志条目

**在合并发现之前**，如果存在 `changelog/best-practice/concepts/changelog.md` 文件，则读取它以获取之前的变更日志条目。每个条目以 `---` 分隔。从这些之前的条目中解析优先操作，以便与当前发现进行比较。这让你能够识别：
- **重复项** — 之前出现过且仍未解决的问题
- **新解决项** — 之前运行中的问题现已修复
- **新项目** — 本次运行中首次出现的问题

如果文件尚不存在，所有项目都是 `NEW`（新）。

---

## 阶段 2：合并发现并生成报告

**等待两个代理完成。** 一旦你有：
- **workflow-concepts-agent 发现** — 包含本地文件读取、外部文档获取和漂移检测的详细分析
- **claude-code-guide 发现** — 关于最新 Claude Code 功能和概念的独立研究

交叉对比两者。专用代理提供针对 CONCEPTS 的漂移分析，而 claude-code-guide 代理可能会发现它遗漏的内容（例如最近的变更、未记录的功能或网页搜索的上下文）。标记两者之间的任何矛盾，由用户解决。

**执行验证检查清单（如果存在）：** 对于 `changelog/best-practice/concepts/verification-checklist.md` 中的每条规则，执行检查。在报告中包含 **验证日志** 部分。

**必要时更新检查清单：** 如果发现揭示了现有检查清单规则未涵盖的新漂移类型，则向 `changelog/best-practice/concepts/verification-checklist.md` 追加新规则。如果文件不存在，则创建它。规则必须包含：类别、检查内容、深度级别、对比来源、添加日期和来源。

还要将当前发现与之前的变更日志条目（来自阶段 1）进行比较。对于每个优先操作，标记为：
- `NEW` — 此问题首次出现
- `RECURRING` — 在之前的运行中出现过且仍未解决（包含首次出现的运行日期）
- `RESOLVED` — 在之前的运行中出现过但现已修复（包含解决日期）

生成包含以下部分的结构化报告：

1. **缺失的概念** — 官方文档中存在但 CONCEPTS 表格中缺失的功能/概念，包含：
   - 官方名称和文档 URL
   - 推荐的位置列值
   - 推荐的描述列值
   - 可直接粘贴的确切 markdown 表格行
   - 引入版本（如已知）
2. **变更的概念** — 名称、URL、位置或描述已变更的概念
3. **弃用/移除的概念** — CONCEPTS 表格中存在但官方文档中不再存在的概念
4. **URL 准确性** — 每个概念的 URL 验证
5. **描述准确性** — 每个概念的描述/位置验证
6. **徽章准确性** — 徽章链接验证和缺失徽章建议
7. **claude-code-guide 代理发现** — 代理发现的专用代理未捕获的独特见解。仅包含增加新信息的发现。标记矛盾之处。

以优先级排序的 **操作项目** 汇总表结束：

```
Priority Actions:
#  | Type                | Action                                     | Status
1  | Missing Concept     | Add <concept> row to CONCEPTS table         | NEW
2  | Changed URL         | Update <concept> docs link                  | NEW
3  | Changed Description | Update <concept> description                | RECURRING (first seen: <date>)
4  | Deprecated Concept  | Remove <concept> row from CONCEPTS table    | NEW
5  | Broken Badge        | Fix badge link for <concept>                | NEW
```

同时包含 **自上次运行以来已解决** 部分，列出之前运行中不再是问题的项目。

---

## 阶段 2.5：追加摘要到变更日志

**此阶段是强制性的 — 必须在向用户展示报告之前执行。**

读取现有的 `changelog/best-practice/concepts/changelog.md` 文件，然后在末尾**追加**（不要覆盖）新条目。如果文件不存在，先创建状态图例表，然后是第一个条目。条目格式必须如下：

```markdown
---

## [<YYYY-MM-DD HH:MM AM/PM PKT>] Claude Code v<VERSION>

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH/MED/LOW | <type> | <action description> | <status> |
| ... | ... | ... | ... | ... |
```

**状态格式 — 必须使用以下三种格式之一：**
- `COMPLETE (reason)` — 已采取行动并成功解决
- `INVALID (reason)` — 发现不正确、不适用或有意为之
- `ON HOLD (reason)` — 行动推迟，等待外部依赖或用户决定

`(reason)` 是必需的，必须简要解释做了什么或原因。

**追加规则：**
- 始终追加 — 永远不要覆盖或替换之前的条目
- 日期和时间是命令在巴基斯坦标准时间（PKT，UTC+5）执行的时间；通过运行 `TZ=Asia/Karachi date "+%Y-%m-%d %I:%M %p PKT"` 获取。版本来自代理发现
- 每个条目以 `---` 分隔
- **仅包含 HIGH、MEDIUM 或 LOW 优先级的项目** — 省略 NONE 优先级项目

---

## 阶段 2.6：更新最后更新徽章

**此阶段是强制性的 — 必须在阶段 2.5 之后立即执行，在展示报告之前。**

更新 `README.md` 顶部（第 3 行）的 "Last Updated" 徽章。运行 `TZ=Asia/Karachi date "+%b %d, %Y %-I:%M %p PKT"` 获取时间，对其进行 URL 编码（空格转为 `%20`，逗号转为 `%2C`），并替换徽章中的日期部分。

**不要将徽章更新作为操作项目记录在变更日志或报告中。**

---

## 阶段 2.7：验证所有 CONCEPTS URL

**此阶段是强制性的 — 必须在阶段 2.6 之后执行，在展示报告之前。**

对于 CONCEPTS 表格中的每个概念：

1. **外部文档 URL**（例如 `https://code.claude.com/docs/en/skills`）：使用 WebFetch 获取每个 URL 并验证返回有效页面。标记任何失效或已移动的链接。
2. **本地徽章链接**（例如 `best-practice/claude-commands.md`）：使用 Read 工具验证文件存在。标记任何损坏的链接。
3. **实现徽章链接**（例如 `.claude/commands/`）：验证路径存在。

在报告中包含 **URL 验证日志**：

```
URL Validation Log:
#  | Concept     | URL Type  | URL                                           | Status | Notes
1  | Commands    | External  | https://code.claude.com/docs/en/skills         | OK     |
2  | Commands    | Badge     | best-practice/claude-commands.md               | OK     |
3  | Sub-Agents  | External  | https://code.claude.com/docs/en/sub-agents     | OK     |
...
```

**如果有任何 URL 损坏**，将它们添加为 HIGH 优先级操作项目。

---

## 阶段 3：提议采取行动

在展示报告（并确认变更日志已更新）后，询问用户：

1. **执行所有操作** — 添加缺失的概念，更新变更的概念，移除弃用的概念
2. **执行特定操作** — 用户选择要执行的编号
3. **仅保存报告** — 不做更改

执行时：
- **缺失的概念**：在 `README.md` 的 CONCEPTS 表格中按照现有格式添加新行：
  ```
  | [**Name**](docs-url) | `location` | Description |
  ```
  仅在相应文件存在时添加徽章（best-practice、implemented）。
- **变更的概念**：更新已变更的特定列
- **弃用的概念**：在移除行之前与用户确认
- **损坏的 URL**：将 URL 修复为当前有效的 URL
- **徽章修复**：更新徽章链接为正确的文件路径
- 保持与现有表格一致的字母顺序或逻辑顺序
- 所有操作完成后，重新验证 CONCEPTS 表格的一致性

---

## 关键规则

1. **在单条消息中并行启动两个代理** — 永远不要顺序启动
2. **在生成报告前等待两个代理** 完成
3. **永远不要猜测** 版本、URL 或日期 — 使用代理提供的数据
4. **缺失的概念是高优先级** — CONCEPTS 表格是开发者首先看到的内容
5. **验证每个 URL** — 损坏的链接会降低整个项目的可信度
6. **不要自动执行** — 始终先展示报告
7. **始终追加到变更日志** — 阶段 2.5 是强制性的。永远不要跳过。永远不要覆盖之前的条目。
8. **与之前的运行比较** — 从变更日志中读取之前的条目，并将每个操作项目标记为 NEW、RECURRING 或 RESOLVED。
9. **如果存在验证检查清单则执行** — 读取 verification-checklist.md 并执行每条规则。如果文件不存在且有发现值得持久化规则，则创建该文件。
10. **始终更新最后更新徽章** — 阶段 2.6 是强制性的。
11. **始终验证所有 CONCEPTS URL** — 阶段 2.7 是强制性的。损坏的 URL 是 HIGH 优先级。
12. **提供可直接粘贴的行** — 对于缺失的概念，包含确切的 markdown 表格行，以便执行时只需复制粘贴。
13. **尊重现有的表格格式** — 匹配现有行的列结构、徽章模式和链接样式。
