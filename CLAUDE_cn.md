# CLAUDE.md

本文件为 Claude Code (claude.ai/code) 在此代码仓库中工作时提供指导。

## 仓库概述

这是一个 Claude Code 配置的最佳实践仓库，展示了技能 (skills)、子代理 (subagents)、钩子 (hooks) 和命令 (commands) 的模式。它作为参考实现，而非应用程序代码库。

## 核心组件

### 天气系统（示例工作流）
通过 **命令 → 代理 → 技能** 架构展示两种不同技能模式的演示：
- `/weather-orchestrator` 命令 (`.claude/commands/weather-orchestrator.md`)：入口点 — 询问用户摄氏/华氏度，调用代理，然后调用 SVG 技能
- `weather-agent` 代理 (`.claude/agents/weather-agent.md`)：使用其预加载的 `weather-fetcher` 技能获取温度（代理技能模式）
- `weather-fetcher` 技能 (`.claude/skills/weather-fetcher/SKILL.md`)：预加载到代理中 — 从 Open-Meteo 获取温度的指令
- `weather-svg-creator` 技能 (`.claude/skills/weather-svg-creator/SKILL.md`)：技能 — 创建 SVG 天气卡片，写入 `orchestration-workflow/weather.svg` 和 `orchestration-workflow/output.md`

两种技能模式：代理技能（通过 `skills:` 字段预加载）vs 技能（通过 `Skill` 工具调用）。完整流程图请参见 `orchestration-workflow/orchestration-workflow.md`。

### 技能定义结构
`.claude/skills/<name>/SKILL.md` 中的技能使用 YAML frontmatter：
- `name`：显示名称和 `/slash-command`（默认为目录名）
- `description`：何时调用（推荐用于自动发现）
- `argument-hint`：自动补全提示（例如 `[issue-number]`）
- `disable-model-invocation`：设为 `true` 以阻止自动调用
- `user-invocable`：设为 `false` 以从 `/` 菜单中隐藏（仅作为背景知识）
- `allowed-tools`：技能激活时无需权限提示即可使用的工具
- `model`：技能激活时使用的模型
- `context`：设为 `fork` 以在隔离的子代理上下文中运行
- `agent`：`context: fork` 的子代理类型（默认为 `general-purpose`）
- `hooks`：作用于该技能的生命周期钩子

### 演示系统
参见 `.claude/rules/presentation.md` — 所有演示相关工作都委托给 `presentation-curator` 代理。

### 钩子系统
`.claude/hooks/` 中的跨平台声音通知系统：
- `scripts/hooks.py`：Claude Code 钩子事件的主处理器
- `config/hooks-config.json`：团队共享配置
- `config/hooks-config.local.json`：个人覆盖配置（git 忽略）
- `sounds/`：按钩子事件组织的音频文件（通过 ElevenLabs TTS 生成）

在 `.claude/settings.json` 中配置的钩子事件：PreToolUse、PostToolUse、UserPromptSubmit、Notification、Stop、SubagentStart、SubagentStop、PreCompact、SessionStart、SessionEnd、Setup、PermissionRequest、TeammateIdle、TaskCompleted、ConfigChange。

特殊处理：git 提交触发 `pretooluse-git-committing` 声音。

## 关键模式

### 子代理编排
子代理**不能**通过 bash 命令调用其他子代理。使用 Agent 工具（在 v2.1.63 中从 Task 重命名；`Task(...)` 仍作为别名可用）：
```
Agent(subagent_type="agent-name", description="...", prompt="...", model="haiku")
```

在子代理定义中要明确工具用法。避免使用模糊术语如 "launch"，这可能被误解为 bash 命令。

### 子代理定义结构
`.claude/agents/*.md` 中的子代理使用 YAML frontmatter：
- `name`：子代理标识符
- `description`：何时调用（使用 "PROACTIVELY" 进行自动调用）
- `tools`：逗号分隔的工具白名单（省略则继承所有）。支持 `Agent(agent_type)` 语法
- `disallowedTools`：要拒绝的工具，从继承或指定的列表中移除
- `model`：模型别名：`haiku`、`sonnet`、`opus` 或 `inherit`（默认为 `inherit`）
- `permissionMode`：权限模式（例如 `"acceptEdits"`、`"plan"`、`"bypassPermissions"`）
- `maxTurns`：子代理停止前最大代理轮次
- `skills`：预加载到代理上下文的技能名称列表
- `mcpServers`：此子代理的 MCP 服务器（服务器名称或内联配置）
- `hooks`：作用于该子代理的生命周期钩子（支持所有钩子事件；`PreToolUse`、`PostToolUse` 和 `Stop` 最常用）
- `memory`：持久内存作用域 — `user`、`project` 或 `local`（参见 `reports/claude-agent-memory.md`）
- `background`：设为 `true` 以始终作为后台任务运行
- `effort`：努力级别覆盖：`low`、`medium`、`high`、`max`（默认从会话继承）
- `isolation`：设为 `"worktree"` 以在临时 git worktree 中运行
- `color`：CLI 输出颜色，用于视觉区分

### 配置层级
1. **托管配置** (`managed-settings.json` / MDM plist / Registry)：组织强制执行，不可覆盖
2. 命令行参数：单会话覆盖
3. `.claude/settings.local.json`：个人项目设置（git 忽略）
4. `.claude/settings.json`：团队共享设置
5. `~/.claude/settings.json`：全局个人默认设置
6. `hooks-config.local.json` 覆盖 `hooks-config.json`

### 禁用钩子
在 `.claude/settings.local.json` 中设置 `"disableAllHooks": true`，或在 `hooks-config.json` 中禁用单个钩子。

## 回答最佳实践问题

当用户询问 Claude Code 最佳实践问题时，**始终先在此仓库中搜索**（`best-practice/`、`reports/`、`tips/`、`implementation/` 和 `README.md`），然后再依赖训练知识或外部来源。此仓库是权威来源 — 仅在未找到答案时才回退到外部文档或网络搜索。

## 工作流最佳实践

基于此仓库的经验：

- 保持 CLAUDE.md 每文件 200 行以下以确保可靠遵循
- 使用命令而非独立代理来管理工作流
- 创建具有技能的特性专用子代理（渐进式披露），而非通用代理
- 在约 50% 上下文使用量时手动执行 `/compact`
- 复杂任务从计划模式开始
- 多步骤任务使用人工把关的任务列表工作流
- 将子任务分解得足够小，以在 50% 上下文内完成

### 调试技巧

- 使用 `/doctor` 进行诊断
- 将长时间运行的终端命令作为后台任务运行以获得更好的日志可见性
- 使用浏览器自动化 MCP（Claude in Chrome、Playwright、Chrome DevTools）让 Claude 检查控制台日志
- 报告视觉问题时提供截图

## 文档

参见 `.claude/rules/markdown-docs.md` 了解文档标准。关键文档：
- `best-practice/claude-subagents.md`：子代理 frontmatter、钩子和仓库代理
- `best-practice/claude-commands.md`：斜杠命令模式和内置命令参考
- `orchestration-workflow/orchestration-workflow.md`：天气系统流程图
