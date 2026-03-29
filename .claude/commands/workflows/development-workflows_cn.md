---
description: 通过并行研究 8 个工作流仓库来更新开发工作流表
---

# 工作流 — 开发工作流

通过并行研究 8 个仓库来更新 `README.md` 中的开发工作流表。启动代理、合并结果、展示变更、经批准后更新表格。

---

## 8 个仓库

| # | 仓库 | 所有者 |
|---|------|-------|
| 1 | `github/spec-kit` | GitHub (John Lam / Den Delimarsky) |
| 2 | `Fission-AI/OpenSpec` | Fission-AI (@0xTab) |
| 3 | `humanlayer/humanlayer` | HumanLayer (Dex Horthy) |
| 4 | `affaan-m/everything-claude-code` | Affaan Mustafa |
| 5 | `gsd-build/get-shit-done` | Lex Christopherson |
| 6 | `obra/superpowers` | Jesse Vincent |
| 7 | `garrytan/gstack` | Garry Tan (YC CEO) |
| 8 | `bmad-code-org/BMAD-METHOD` | BMAD Code Org |

---

## 表格格式

README 表格包含以下列：

```markdown
| Name | ★ | Uniqueness | Plan | <img src="!/tags/a.svg" height="14"> | <img src="!/tags/c.svg" height="14"> | <img src="!/tags/s.svg" height="14"> |
```

- **Name**: `[短名称](github-url)` — 使用项目名称，而非 owner/repo
- **★**: 星标数四舍五入为 `k`（例如：98k、10k、4.1k）。低于 1000 则显示精确数字
- **Uniqueness**: 2-3 个 shields.io 徽章标签，使用 `![tag](https://img.shields.io/badge/TAG-ddf4ff)`。空格用下划线 `_`，连字符用 `--`，`+` 用 `%2B`，`/` 用 `%2F`
- **Plan**: 图标 + Plan 实现的链接名称。图标：`<img src="!/tags/c.svg" height="14">` 表示命令，`<img src="!/tags/a.svg" height="14">` 表示代理，`<img src="!/tags/s.svg" height="14">` 表示技能。名称链接到仓库中的实际文件
- **Agent/Command/Skill 计数**: 仅显示数字（例如：`25`、`0`、`108+`）

**排序顺序**: 按星标数降序排列（最高在前）。不要按 Plan 类型分组。

---

## 阶段 0：读取当前状态

读取以下文件：

1. `README.md` — `## ⚙️ DEVELOPMENT WORKFLOWS` 表格（记录当前的星标、标签、Plan 链接、计数）
2. `changelog/development-workflows/changelog.md` — 之前的变更日志条目

---

## 阶段 1：启动 2 个研究代理

**立即**在**单条消息**中生成两个代理（并行）。每个使用 `subagent_type: "development-workflows-research-agent"`。

### 代理 1（3 个仓库）

> 研究以下 3 个 Claude Code 工作流仓库：
>
> **仓库 1: github/spec-kit** (https://github.com/github/spec-kit)
> **仓库 2: affaan-m/everything-claude-code** (https://github.com/affaan-m/everything-claude-code)
> **仓库 3: obra/superpowers** (https://github.com/obra/superpowers)
>
> 对于每个仓库，返回：
>
> 1. **Stars** — 使用 GitHub API `https://api.github.com/repos/{owner}/{repo}`，读取 `stargazers_count`。四舍五入为 `k`。
> 2. **Agent 计数** — 统计 `agents/` 或 `.claude/agents/` 中的 `.md` 文件数。对于 obra，还要统计由技能调度的隐式子代理。
> 3. **Skill 计数** — 统计 `skills/` 或 `.claude/skills/` 中的文件夹数。
> 4. **Command 计数** — 统计 `commands/` 或 `.claude/commands/` 中的 `.md` 文件数。对于 spec-kit，统计 `templates/commands/` 中的文件。
> 5. **Plan 实现** — 找到 Plan/规划代理、技能或命令。返回其名称、类型（agent/skill/command）和文件路径。
> 6. **Uniqueness 标签** — 2-3 个简短标签（每个 2-3 个词），描述此工作流的独特之处。
> 7. **重要变更** — 是否有重大近期变更？新代理/技能/命令、主要版本？
>
> 按仓库返回结构化报告：
> ```
> REPO: github/spec-kit
> STARS: <number>k
> AGENTS: <count>
> COMMANDS: <count>
> SKILLS: <count>
> PLAN: <name> (<type>) — <file-path>
> TAGS: <tag1>, <tag2>, <tag3>
> CHANGES: <changes or "No significant changes">
> ```

### 代理 2（5 个仓库）

> 研究以下 5 个 Claude Code 工作流仓库：
>
> **仓库 1: Fission-AI/OpenSpec** (https://github.com/Fission-AI/OpenSpec)
> **仓库 2: humanlayer/humanlayer** (https://github.com/humanlayer/humanlayer)
> **仓库 3: gsd-build/get-shit-done** (https://github.com/gsd-build/get-shit-done)
> **仓库 4: garrytan/gstack** (https://github.com/garrytan/gstack)
> **仓库 5: bmad-code-org/BMAD-METHOD** (https://github.com/bmad-code-org/BMAD-METHOD)
>
> 对于每个仓库，返回：
>
> 1. **Stars** — 使用 GitHub API `https://api.github.com/repos/{owner}/{repo}`，读取 `stargazers_count`。四舍五入为 `k`。
> 2. **Agent 计数** — 统计 `agents/` 或 `.claude/agents/` 中的 `.md` 文件数。对于 BMAD，统计 `src/bmm-skills/` 中的 agent-persona 技能。
> 3. **Skill 计数** — 统计 `skills/` 或 `.claude/skills/` 中的文件夹数。对于 gstack，技能是根级别目录中包含 SKILL.md 的目录。对于 BMAD，统计 `src/bmm-skills/` 和 `src/core-skills/` 中的所有技能。
> 4. **Command 计数** — 统计 `commands/` 或 `.claude/commands/` 中的 `.md` 文件数。对于 GSD，统计 `commands/gsd/` 中的文件。对于 OpenSpec，统计 `/opsx:*` 命令。对于 BMAD，计数为 0（命令在安装时生成）。
> 5. **Plan 实现** — 找到 Plan/规划代理、技能或命令。返回其名称、类型（agent/skill/command）和文件路径。
> 6. **Uniqueness 标签** — 2-3 个简短标签（每个 2-3 个词），描述此工作流的独特之处。
> 7. **重要变更** — 是否有重大近期变更？新代理/技能/命令、主要版本？
>
> 按仓库返回结构化报告：
> ```
> REPO: Fission-AI/OpenSpec
> STARS: <number>k
> AGENTS: <count>
> COMMANDS: <count>
> SKILLS: <count>
> PLAN: <name> (<type>) — <file-path>
> TAGS: <tag1>, <tag2>, <tag3>
> CHANGES: <changes or "No significant changes">
> ```

---

## 阶段 2：对比与报告

**等待两个代理完成。** 然后将发现与当前表格进行对比，并展示：

```
Development Workflows — 更新报告
══════════════════════════════════════

发现变更：
  <repo>: ★ <old>k → <new>k | agents <old>→<new> | commands <old>→<new> | skills <old>→<new>
  <repo>: 标签已更新: <old tags> → <new tags>
  <repo>: Plan 链接已变更: <old> → <new>
  ...

无变更：
  <repo>: ✓ (所有值匹配)
  ...

操作项目：
#  | 类型        | 操作                              | 状态
1  | Star        | 更新 <repo> ★ 从 Xk 到 Yk       | NEW/RECURRING
2  | Count       | 更新 <repo> agents 从 X 到 Y     | NEW/RECURRING
3  | Tags        | 更新 <repo> 标签                   | NEW/RECURRING
4  | Plan        | 更新 <repo> Plan 链接              | NEW/RECURRING
5  | Sort        | 移动 <repo> (Plan 类型已变更)      | NEW/RECURRING
```

与之前的变更日志条目对比，并将项目标记为 `NEW`、`RECURRING` 或 `RESOLVED`。

---

## 阶段 2.5：追加到变更日志

**必须执行** — 在向用户展示之前始终执行。

读取 `changelog/development-workflows/changelog.md`，然后**追加**一个新条目。如果文件不存在，先创建状态图例，然后添加第一个条目。

```markdown
---

## [<YYYY-MM-DD HH:MM AM/PM PKT>] 开发工作流更新

| # | 优先级 | 类型 | 操作 | 状态 |
|---|----------|------|--------|--------|
| 1 | HIGH/MED/LOW | <type> | <action> | <status> |
```

通过 `TZ=Asia/Karachi date "+%Y-%m-%d %I:%M %p PKT"` 获取时间。状态必须是以下之一：
- `COMPLETE (reason)` | `INVALID (reason)` | `ON HOLD (reason)`

始终追加，切勿覆盖。

---

## 阶段 2.6：更新最后更新徽章

**必须执行** — 在阶段 2.5 之后执行。

更新 `README.md` 第 4 行的徽章。通过 `TZ=Asia/Karachi date "+%b %d, %Y %-I:%M %p PKT"` 获取时间，进行 URL 编码，替换徽章中的日期。不要将此记录为操作项目。

---

## 阶段 3：执行

询问用户：**(1) 全部执行** | **(2) 选择执行** | **(3) 跳过**

执行时，编辑 `README.md` 中的 `## ⚙️ DEVELOPMENT WORKFLOWS` 表格：
- 更新每行的星标、标签、Plan 链接、计数
- 保持排序顺序：星标降序（最高在前）。不要按 Plan 类型分组
- 精确匹配现有格式（图标、徽章 URL、链接样式）

---

## 规则

1. **并行启动两个代理** — 单条消息，切勿顺序执行
2. **不要猜测** — 仅使用代理返回的数据
3. **不要自动执行** — 先展示报告，等待批准
4. **始终追加变更日志** 和 **始终更新徽章** — 必须执行
5. **按星标降序排列** — 星标最高在前，不要按 Plan 类型分组
6. **标签使用 shields.io** — `![tag](https://img.shields.io/badge/TAG-ddf4ff)`，空格用 `_`，连字符用 `--`
7. **Plan 链接必须指向实际文件** — 而非仓库根目录
8. **Agents、commands、skills 是不同的** — 从各自目录统计，不要混淆
9. **统一四舍五入星标数** — `k` 后缀（98k、10k、4.1k）。低于 1000 显示精确数字
10. **与之前的变更日志对比** — 将项目标记为 NEW、RECURRING 或 RESOLVED
