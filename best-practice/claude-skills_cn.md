# 技能最佳实践

![最后更新](https://img.shields.io/badge/Last_Updated-Mar%2025%2C%202026%208%3A06%20PM%20PKT-white?style=flat&labelColor=555)<br>
[![已实现](https://img.shields.io/badge/Implemented-2ea44f?style=flat)](../implementation/claude-skills-implementation.md)

Claude Code 技能 —— frontmatter 字段与官方内置技能。

<table width="100%">
<tr>
<td><a href="../">← 返回 Claude Code 最佳实践</a></td>
<td align="right"><img src="../!/claude-jumping.svg" alt="Claude" width="60" /></td>
</tr>
</table>

---

## Frontmatter 字段 (11)

| 字段 | 类型 | 必填 | 描述 |
|------|------|------|------|
| `name` | string | 否 | 显示名称和 `/slash-command` 标识符。如省略则默认为目录名 |
| `description` | string | 推荐 | 技能的功能描述。显示在自动补全中，并用于 Claude 自动发现 |
| `argument-hint` | string | 否 | 自动补全时显示的提示（例如 `[issue-number]`、`[filename]`） |
| `disable-model-invocation` | boolean | 否 | 设为 `true` 可阻止 Claude 自动调用此技能 |
| `user-invocable` | boolean | 否 | 设为 `false` 可从 `/` 菜单中隐藏 —— 技能变为纯背景知识，专用于 agent 预加载 |
| `allowed-tools` | string | 否 | 此技能激活时无需权限提示即可使用的工具 |
| `model` | string | 否 | 此技能运行时使用的模型（如 `haiku`、`sonnet`、`opus`） |
| `effort` | string | 否 | 调用时覆盖模型努力程度（`low`、`medium`、`high`、`max`） |
| `context` | string | 否 | 设为 `fork` 可在隔离的 subagent 上下文中运行技能 |
| `agent` | string | 否 | 当设置 `context: fork` 时的 subagent 类型（默认：`general-purpose`） |
| `hooks` | object | 否 | 作用于该技能的生命周期钩子 |

---

## ![官方](../!/tags/official.svg) **(5)**

| # | 技能 | 描述 |
|---|------|------|
| 1 | `simplify` | 审查变更代码的复用性、质量和效率 —— 重构以消除重复 |
| 2 | `batch` | 批量跨多个文件运行命令 |
| 3 | `debug` | 调试失败的命令或代码问题 |
| 4 | `loop` | 按固定间隔循环运行提示词或斜杠命令（最长 3 天） |
| 5 | `claude-api` | 使用 Claude API 或 Anthropic SDK 构建应用 —— 当检测到 `anthropic` / `@anthropic-ai/sdk` 导入时触发 |

另见：[官方技能仓库](https://github.com/anthropics/skills/tree/main/skills) 获取社区维护的可安装技能。

---

## 来源

- [Claude Code 技能 —— 文档](https://code.claude.com/docs/en/skills)
- [单体仓库中的技能发现](../reports/claude-skills-for-larger-mono-repos.md)
- [Claude Code 更新日志](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md)
