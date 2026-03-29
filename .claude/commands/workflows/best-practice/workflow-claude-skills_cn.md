---
description: 跟踪 Claude Code 技能报告变更并查找需要更新的内容
argument-hint: [要检查的版本数量，默认为 10]
---

# 工作流变更日志 — 技能报告

你是 claude-code-best-practice 项目的协调员。你的工作是启动研究代理，等待其结果，并生成一份关于**技能参考**报告（`best-practice/claude-skills.md`）漂移情况的报告。

此工作流仅检查**两种类型的漂移**：
1. **Frontmatter 字段** — 官方文档中新增或移除的任何字段
2. **官方内置技能** — 新增或移除的任何内置技能

**要检查的版本数：** `$ARGUMENTS`（如果为空或不是数字，默认为 10）

这是一个**先读取后报告**的工作流。启动代理，合并发现，并生成报告。仅在用户批准后采取行动。

---

## 阶段 1：启动研究代理

使用以下提示词生成 `workflow-claude-skills-agent`：

> 研究 claude-code-best-practice 项目的技能报告漂移情况。检查最近 $ARGUMENTS 个版本（默认：10）。
>
> 获取这两个外部来源：
> 1. 技能参考：https://code.claude.com/docs/en/skills
> 2. 变更日志：https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
>
> 然后读取本地报告（`best-practice/claude-skills.md`）。
>
> 仅检查以下两项内容：
> 1. **Frontmatter 字段**：将官方文档支持的技能 frontmatter 字段与报告中的 Frontmatter 字段表进行对比。标记任何新增或移除的字段。
> 2. **官方内置技能**：将官方文档的内置技能列表（以及变更日志中提到的任何新增内置技能）与报告中的官方技能表进行对比。标记任何新增或移除的技能。

---

## 阶段 2：读取之前的变更日志条目

**在代理运行期间**，读取 `changelog/best-practice/claude-skills/changelog.md` 获取最近 25 条条目。解析优先操作项以识别：
- **重复项** — 之前出现过且仍未解决的问题
- **新项目** — 首次出现的问题
- **已解决项** — 之前标记现已修复的问题

---

## 阶段 3：生成报告

**等待代理完成。** 生成包含以下部分的报告：

1. **Frontmatter 字段变更** — 官方文档与我们的报告中新增或移除的字段
2. **官方内置技能变更** — 与我们的表格相比新增或移除的内置技能

最后以优先级排序的**行动项目**汇总表结束。每个项目必须包含一个 `Status` 列，显示 `NEW`（新增）、`RECURRING (first seen: <date>)`（重复，首次出现于：<日期>）或 `RESOLVED`（已解决）：

```
Priority Actions:
#  | Type              | Action                                | Status
1  | New Field         | Add <field> to frontmatter table      | NEW
2  | Removed Field     | Remove <field> from table             | RECURRING (first seen: <date>)
3  | New Skill         | Add <skill> to official skills table   | NEW
4  | Removed Skill     | Remove <skill> from table             | NEW
```

还应包含一个**自上次运行以来已解决**部分，列出之前运行中现已不再是问题的项目。

---

## 阶段 3.5：追加摘要到变更日志

**此阶段为强制性 — 在向用户展示报告之前必须始终执行。**

读取现有的 `changelog/best-practice/claude-skills/changelog.md` 文件，然后在末尾**追加**（切勿覆盖）一个新条目。条目格式必须严格如下：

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
- `INVALID (reason)` — 发现结果不正确、不适用或故意为之
- `ON HOLD (reason)` — 行动延期，等待外部依赖或用户决定

`(reason)` 是强制性的，必须简要说明已完成的工作或原因。

**追加规则：**
- 始终追加 — 切勿覆盖或替换之前的条目
- 日期和时间为命令执行时的巴基斯坦标准时间（PKT，UTC+5）；通过运行 `TZ=Asia/Karachi date "+%Y-%m-%d %I:%M %p PKT"` 获取。版本来自代理发现
- 如果 `changelog/best-practice/claude-skills/changelog.md` 不存在或为空，先创建状态图例表（见文件顶部），然后是第一条条目
- 每个条目以 `---` 分隔
- **仅包含 HIGH、MEDIUM 或 LOW 优先级的项目** — 省略 NONE 优先级项目

---

## 阶段 3.6：更新最后更新徽章

**此阶段为强制性 — 必须在阶段 3.5 之后立即执行，在展示报告之前。**

更新 `best-practice/claude-skills.md` 顶部的"最后更新"徽章。运行 `TZ=Asia/Karachi date "+%b %d, %Y %-I:%M %p PKT"` 获取时间，对其进行 URL 编码（空格转为 `%20`，逗号转为 `%2C`），并替换徽章中的日期部分。如果 Claude Code 版本已更改，也更新徽章中的版本。

**不要将徽章更新记录为变更日志或报告中的行动项目。** 徽章同步是每次运行的常规操作，而非发现项。

---

## 阶段 4：提供执行选项

在展示报告后（并确认变更日志和徽章都已更新），询问用户：

1. **执行所有操作** — 应用所有变更
2. **执行特定操作** — 用户选择要执行的编号
3. **仅保存报告** — 不做变更

执行时：
- **新增字段**：添加到 Frontmatter 字段表，包含正确的类型、必填状态和来自官方文档的描述
- **移除字段**：移除前与用户确认
- **新增技能**：添加到官方技能表，包含正确的编号、技能名称和描述
- **移除技能**：移除前与用户确认
- 在任何新增或移除操作后，更新 `## Frontmatter Fields (N)` 和 `## ![Official](...) **(N)**` 标题中的计数

---

## 关键规则

1. **切勿猜测**版本或日期 — 使用来自代理的数据
2. **交叉验证字段计数** — 报告字段计数必须与官方文档匹配
3. **交叉验证技能计数** — 报告技能计数必须与官方文档匹配
4. **不要自动执行** — 始终先展示报告
5. **始终追加到变更日志** — 阶段 3.5 是强制性的。切勿跳过。切勿覆盖之前的条目。
6. **始终更新最后更新徽章** — 阶段 3.6 是强制性的。切勿跳过。
7. **与之前运行对比** — 读取变更日志中最近 25 条条目，并将每个行动项标记为 NEW、RECURRING 或 RESOLVED。
8. **区分内置与可安装** — 仅跟踪随 Claude Code 一起提供的技能（内置）。不要跟踪官方技能仓库中的技能— 那些是可安装的，而非内置。
