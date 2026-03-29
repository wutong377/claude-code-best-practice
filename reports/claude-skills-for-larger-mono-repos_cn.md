# 理解大型 Monorepo 中的 Claude Skills 发现机制

在 monorepo 中使用 Claude Code 时，理解 skills 如何被发现和加载到上下文中对于有效组织项目特定功能至关重要。

<table width="100%">
<tr>
<td><a href="../">← 返回 Claude Code 最佳实践</a></td>
<td align="right"><img src="../!/claude-jumping.svg" alt="Claude" width="60" /></td>
</tr>
</table>

## 与 CLAUDE.md 的重要区别

**Skills 的加载行为与 CLAUDE.md 文件不同。** 虽然 CLAUDE.md 文件会向上遍历目录树（祖先加载），但 skills 使用不同的发现机制，专注于项目内的嵌套目录。

## Skills 如何被发现

### 1. 标准 Skill 位置

Skills 从以下固定位置加载，基于作用域：

| 位置 | 路径 | 适用范围 |
|----------|------|------------|
| 企业级 | 托管设置 | 组织内所有用户 |
| 个人级 | `~/.claude/skills/<skill-name>/SKILL.md` | 你的所有项目 |
| 项目级 | `.claude/skills/<skill-name>/SKILL.md` | 仅此项目 |
| 插件级 | `<plugin>/skills/<skill-name>/SKILL.md` | 启用插件的区域 |

### 2. 从嵌套目录自动发现

当你在子目录中处理文件时，Claude Code 会自动从嵌套的 `.claude/skills/` 目录中发现 skills。例如，如果你正在编辑 `packages/frontend/` 中的文件，Claude Code 也会查找 `packages/frontend/.claude/skills/` 中的 skills。

这支持了包拥有自己 skills 的 monorepo 设置。

## 示例 Monorepo 结构

考虑一个典型的具有独立包的 monorepo：

```
/mymonorepo/
├── .claude/
│   └── skills/
│       └── shared-conventions/SKILL.md    # 项目级 skill
├── packages/
│   ├── frontend/
│   │   ├── .claude/
│   │   │   └── skills/
│   │   │       └── react-patterns/SKILL.md  # 前端专用 skill
│   │   └── src/
│   │       └── App.tsx
│   ├── backend/
│   │   ├── .claude/
│   │   │   └── skills/
│   │   │       └── api-design/SKILL.md      # 后端专用 skill
│   │   └── src/
│   └── shared/
│       ├── .claude/
│       │   └── skills/
│       │       └── utils-patterns/SKILL.md  # 共享工具 skill
│       └── src/
```

## 场景 1：刚在根目录启动 Claude（尚未编辑任何文件）

当你从 `/mymonorepo/` 运行 Claude Code 且尚未编辑任何文件时：

```bash
cd /mymonorepo
claude
# 刚启动 - 尚未编辑任何文件
```

| Skill | 在上下文中？ | 原因 |
|-------|-------------|--------|
| `shared-conventions` | **是** | 根目录 `.claude/skills/` 中的项目级 skill |
| `react-patterns` | **否** | 未发现 - 尚未处理 `packages/frontend/` 中的文件 |
| `api-design` | **否** | 未发现 - 尚未处理 `packages/backend/` 中的文件 |
| `utils-patterns` | **否** | 未发现 - 尚未处理 `packages/shared/` 中的文件 |

## 场景 2：编辑包中文件后

在你让 Claude 编辑 `packages/frontend/src/App.tsx` 之后：

| Skill | 在上下文中？ | 原因 |
|-------|-------------|--------|
| `shared-conventions` | **是** | 根目录 `.claude/skills/` 中的项目级 skill |
| `react-patterns` | **是** | 编辑 `packages/frontend/` 中文件时发现 |
| `api-design` | **否** | 仍未发现 - 尚未处理 `packages/backend/` 中的文件 |
| `utils-patterns` | **否** | 仍未发现 - 尚未处理 `packages/shared/` 中的文件 |

**关键洞察**：嵌套 skills 是**按需**发现的，当你处理那些目录中的文件时。它们不会在会话开始时预加载。

## 关键行为：描述 vs 完整内容

Skill 描述会被加载到上下文中，以便 Claude 知道有哪些可用，但**完整的 skill 内容只在调用时加载**。这是一个重要的优化：

- **描述**：始终在上下文中（在字符预算内）
- **完整内容**：调用 skill 时按需加载

> 注意：预加载了 skills 的子代理工作方式不同 - 完整的 skill 内容会在启动时注入。

## 优先级顺序（当 Skills 同名时）

当 skills 在不同层级共享相同名称时，优先级更高的位置会胜出：

| 优先级 | 位置 | 作用域 |
|----------|----------|-------|
| 1（最高） | 企业级 | 组织范围 |
| 2 | 个人级（`~/.claude/skills/`） | 你的所有项目 |
| 3（最低） | 项目级（`.claude/skills/`） | 仅此项目 |

插件 skills 使用 `plugin-name:skill-name` 命名空间，因此不会与其他层级冲突。

## 为什么这种设计适用于 Monorepo

- **包特定的 skills 保持隔离** - 在 `packages/frontend/` 工作的前端开发者可以获得前端特定的 skills，而不会有后端 skills 混杂在上下文中。

- **自动发现减少配置** - 无需显式注册包级别的 skills；当你处理那些目录时它们会被发现。

- **上下文得到优化** - 只有描述最初加载，嵌套 skills 按需发现。

- **团队可以维护自己的 skills** - 每个包团队可以定义特定于其领域的 skills，无需与其他团队协调。

## 字符预算考虑

Skill 描述会被加载到上下文中，最多达到字符预算（默认 15,000 字符）。在拥有许多包和 skills 的大型 monorepo 中，你可能会达到此限制。

- 运行 `/context` 检查关于被排除 skills 的警告
- 设置 `SLASH_COMMAND_TOOL_CHAR_BUDGET` 环境变量以增加限制

## 最佳实践

1. **将共享工作流放在根目录 `.claude/skills/`** - 仓库范围的约定、提交工作流和共享模式。

2. **将包特定的 skills 放在包的 `.claude/skills/`** - 框架特定的模式、组件约定、该包独有的测试工具。

3. **对危险的 skills 使用 `disable-model-invocation: true`** - 部署或破坏性 skills 应该需要用户显式调用。

4. **保持 skill 描述简洁** - 描述始终在上下文中（在字符预算内），因此冗长的描述会浪费上下文空间。

5. **在 skill 名称中使用命名空间** - 考虑使用包名作为前缀（例如 `frontend-review`、`backend-deploy`）以避免混淆。

## 比较：Skills vs CLAUDE.md 加载

| 行为 | CLAUDE.md | Skills |
|----------|-----------|--------|
| 祖先加载（向上遍历目录树） | 是 | 否 |
| 嵌套/后代发现（向下遍历目录树） | 是（延迟） | 是（自动发现） |
| 全局位置 | `~/.claude/CLAUDE.md` | `~/.claude/skills/` |
| 项目位置 | `.claude/` 或仓库根目录 | `.claude/skills/` |
| 内容加载 | 完整内容 | 仅描述（调用时加载完整内容） |

---

## 来源

- [Claude Code 文档 - 使用 Skills 扩展 Claude](https://code.claude.com/docs/en/skills)
- [Claude Code 文档 - 从嵌套目录自动发现](https://code.claude.com/docs/en/skills#automatic-discovery-from-nested-directories)
