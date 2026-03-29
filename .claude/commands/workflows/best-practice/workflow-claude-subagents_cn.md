---
description: 追踪 Claude Code 子代理报告变更并找出需要更新的内容
argument-hint: [要检查的版本数量，默认为 10]
---

# 工作流变更日志 — 子代理报告

你是 claude-code-best-practice 项目的协调员。你的工作是启动研究代理，等待其结果，并生成一份关于**子代理参考**报告（`best-practice/claude-subagents.md`）漂移情况的报告。

此工作流仅检查**两种类型的漂移**：
1. **Frontmatter 字段** — 官方文档中新增或移除的任何字段
2. **官方子代理** — 新增或移除的任何内置代理

**要检查的版本数：** `$ARGUMENTS`（若为空或非数字则默认为 10）

这是一个**先读取后报告**的工作流。启动代理，合并发现，并生成报告。仅在用户批准后采取行动。

---

## 阶段 1：启动研究代理

使用以下提示词启动 `workflow-claude-subagents-agent`：

> 研究 claude-code-best-practice 项目的子代理报告漂移情况。检查最近 $ARGUMENTS 个版本（默认：10）。
>
> 获取以下 2 个外部来源：
> 1. 子代理参考：https://code.claude.com/docs/en/sub-agents
> 2. 变更日志：https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
>
> 然后阅读本地报告（`best-practice/claude-subagents.md`）。
>
> 仅检查以下两点：
> 1. **Frontmatter 字段**：比较官方文档支持的 frontmatter 字段表与报告中的 Frontmatter 字段表。标记任何新增或移除的字段。
> 2. **官方子代理**：比较官方文档的内置子代理列表与报告中的官方代理表。标记任何新增或移除的代理。

---

## 阶段 2：读取之前的变更日志条目

**在代理运行期间**，阅读 `changelog/best-practice/claude-subagents/changelog.md` 获取最近 25 条条目。解析优先操作项以识别：
- **重复项** — 之前出现过且仍未解决的问题
- **新项目** — 首次出现的问题
- **已解决项** — 之前标记现已修复的问题

---

## 阶段 3：生成报告

**等待代理完成。** 生成包含以下部分的报告：

1. **Frontmatter 字段变更** — 官方文档相比我们报告中新增或移除的字段
2. **官方子代理变更** — 相比我们表格中新增或移除的内置代理

以优先级排序的**操作项**汇总表结束。每项必须包含 `Status` 列，显示 `NEW`（新增）、`RECURRING (first seen: <date>)`（重复，首次出现于：<日期>）或 `RESOLVED`（已解决）：

```
Priority Actions:
#  | Type           | Action                              | Status
1  | New Field      | Add <field> to frontmatter table    | NEW
2  | Removed Field  | Remove <field> from table           | RECURRING (first seen: <date>)
3  | New Agent      | Add <agent> to official agents table | NEW
4  | Removed Agent  | Remove <agent> from table           | NEW
```

还需包含**自上次运行以来已解决**部分，列出之前运行中现已不再是问题的项目。

---

## 阶段 3.5：追加摘要到变更日志

**此阶段为强制执行 — 必须在向用户展示报告之前完成。**

阅读现有的 `changelog/best-practice/claude-subagents/changelog.md` 文件，然后在末尾**追加**（不要覆盖）新条目。条目格式必须严格如下：

```markdown
---

## [<YYYY-MM-DD HH:MM AM/PM PKT>] Claude Code v<VERSION>

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH/MED/LOW | <type> | <action description> | <status> |
| ... | ... | ... | ... | ... |
```

**Status 格式 — 必须使用以下三种格式之一：**
- `COMPLETE (reason)` — 已采取行动并成功解决
- `INVALID (reason)` — 发现不正确、不适用或为有意为之
- `ON HOLD (reason)` — 行动推迟，等待外部依赖或用户决策

`(reason)` 为必填项，必须简要说明已执行的操作或原因。

**追加规则：**
- 始终追加 — 绝不覆盖或替换之前的条目
- 日期和时间为命令执行时的巴基斯坦标准时间（PKT，UTC+5）；通过运行 `TZ=Asia/Karachi date "+%Y-%m-%d %I:%M %p PKT"` 获取。版本号来自代理发现
- 若 `changelog/best-practice/claude-subagents/changelog.md` 不存在或为空，先创建包含状态说明表（见文件顶部）的内容，然后添加首条条目
- 每个条目以 `---` 分隔
- **仅包含 HIGH、MEDIUM 或 LOW 优先级的项目** — 省略 NONE 优先级项目

---

## 阶段 3.6：更新最后更新徽章

**此阶段为强制执行 — 必须在阶段 3.5 完成后立即执行，在展示报告之前。**

更新 `best-practice/claude-subagents.md` 顶部的"最后更新"徽章。运行 `TZ=Asia/Karachi date "+%b %d, %Y %-I:%M %p PKT"` 获取时间，进行 URL 编码（空格转为 `%20`，逗号转为 `%2C`），并替换徽章中的日期部分。若 Claude Code 版本有变化，也需更新徽章中的版本号。

**不要将徽章更新作为操作项记录在变更日志或报告中。** 徽章同步是每次运行的常规部分，不属于发现项。

---

## 阶段 4：提供执行操作选项

展示报告后（并确认变更日志和徽章均已更新），询问用户：

1. **执行所有操作** — 应用所有变更
2. **执行特定操作** — 用户选择要执行的编号
3. **仅保存报告** — 不做变更

执行时：
- **新字段**：添加到 Frontmatter 字段表，包含正确的类型、必填状态和来自官方文档的描述
- **移除的字段**：移除前与用户确认
- **新代理**：添加到官方代理表，包含正确的编号、名称、模型、工具和描述
- **移除的代理**：移除前与用户确认

---

## 关键规则

1. **绝不猜测**版本或日期 — 使用代理提供的数据
2. **交叉验证字段数量** — 报告的字段数量必须与官方文档匹配
3. **交叉验证代理数量** — 报告的代理数量必须与官方文档匹配
4. **不要自动执行** — 始终先展示报告
5. **始终追加到变更日志** — 阶段 3.5 为强制执行。绝不可跳过。绝不可覆盖之前的条目。
6. **始终更新最后更新徽章** — 阶段 3.6 为强制执行。绝不可跳过。
7. **与之前运行进行比较** — 读取变更日志中最近 25 条条目，并将每个操作项标记为 NEW、RECURRING 或 RESOLVED。
