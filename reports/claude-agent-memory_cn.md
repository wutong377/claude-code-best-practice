# Claude Code: Agent Memory Frontmatter

子代理的持久化记忆 —— 使代理能够在会话之间学习、记忆和构建知识。

<table width="100%">
<tr>
<td><a href="../">← 返回 Claude Code 最佳实践</a></td>
<td align="right"><img src="../!/claude-jumping.svg" alt="Claude" width="60" /></td>
</tr>
</table>

---

## 概述

`memory` frontmatter 字段在 **Claude Code v2.1.33**（2026 年 2 月）中引入，为每个子代理提供了独立的持久化 Markdown 知识存储。在此之前，每次代理调用都从零开始。

```yaml
---
name: code-reviewer
description: 审查代码质量和最佳实践
tools: Read, Write, Edit, Bash
model: sonnet
memory: user
---

你是一名代码审查员。在审查代码时，请将你发现的模式、约定和
反复出现的问题更新到你的代理记忆中。
```

---

## 记忆作用域

| 作用域 | 存储位置 | 版本控制 | 共享 | 最佳用途 |
|-------|-----------------|-------------------|--------|----------|
| `user` | `~/.claude/agent-memory/<agent-name>/` | 否 | 否 | 跨项目知识（推荐默认值） |
| `project` | `.claude/agent-memory/<agent-name>/` | 是 | 是 | 团队应共享的项目特定知识 |
| `local` | `.claude/agent-memory-local/<agent-name>/` | 否（git-ignored） | 否 | 个人项目特定知识 |

这些作用域与设置层级结构相对应（`~/.claude/settings.json` → `.claude/settings.json` → `.claude/settings.local.json`）。

---

## 工作原理

1. **启动时**：`MEMORY.md` 的前 200 行会被注入到代理的系统提示中
2. **工具访问**：`Read`、`Write`、`Edit` 会自动启用，以便代理管理其记忆
3. **执行期间**：代理可以自由读写其记忆目录
4. **内容整理**：如果 `MEMORY.md` 超过 200 行，代理会将详细信息移至主题特定文件中

```
~/.claude/agent-memory/code-reviewer/     # user 作用域示例
├── MEMORY.md                              # 主文件（加载前 200 行）
├── react-patterns.md                      # 主题特定文件
└── security-checklist.md                  # 主题特定文件
```

---

## 代理记忆与其他记忆系统对比

| 系统 | 谁写入 | 谁读取 | 作用域 |
|--------|-----------|-----------|-------|
| **CLAUDE.md** | 你（手动） | 主 Claude + 所有代理 | 项目 |
| **自动记忆** | 主 Claude（自动） | 仅主 Claude | 每项目每用户 |
| **`/memory` 命令** | 你（通过编辑器） | 仅主 Claude | 每项目每用户 |
| **代理记忆** | 代理本身 | 仅该特定代理 | 可配置（user/project/local） |

这些系统是**互补的** —— 代理既读取 CLAUDE.md（项目上下文），也读取自己的记忆（代理特定知识）。

---

## 实践示例

```yaml
---
name: api-developer
description: 按照团队约定实现 API 端点
tools: Read, Write, Edit, Bash
model: sonnet
memory: project
skills:
  - api-conventions
  - error-handling-patterns
---

实现 API 端点。遵循你预加载技能中的约定。
在工作中，将架构决策和模式保存到你的记忆中。
```

这结合了**技能**（启动时的静态知识）与**记忆**（随时间积累的动态知识）。

---

## 技巧

- **提示使用记忆** —— 包含明确指令：`"开始前，回顾你的记忆。完成后，将你学到的东西更新到记忆中。"`
- **请求记忆检查** —— 在调用代理时：`"审查此 PR，并检查你的记忆中是否有之前见过的模式。"`
- **选择正确的作用域** —— `user` 用于跨项目，`project` 用于团队共享，`local` 用于个人

---

## 来源

- [创建自定义子代理 — Claude Code 文档](https://code.claude.com/docs/en/sub-agents)
- [管理 Claude 的记忆 — Claude Code 文档](https://code.claude.com/docs/en/memory)
- [Claude Code v2.1.33 发布说明](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md)
