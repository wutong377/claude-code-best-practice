# HOOKS-README
包含 hooks 的所有详细信息、脚本和说明

## Hook 事件概览 - [官方 22 个 Hooks](https://code.claude.com/docs/en/hooks)
Claude Code 提供了多个在工作流不同阶段运行的 hook 事件：

| # | Hook | 描述 | 选项 |
|:-:|------|-------------|---------|
| 1 | `PreToolUse` | 在工具调用之前运行（可以阻止调用） | `async`, `timeout: 5000`, `tool_use_id` |
| 2 | `PermissionRequest` | 当 Claude Code 请求用户权限时运行 | `async`, `timeout: 5000`, `permission_suggestions` |
| 3 | `PostToolUse` | 在工具调用成功完成后运行 | `async`, `timeout: 5000`, `tool_response`, `tool_use_id` |
| 4 | `PostToolUseFailure` | 在工具调用失败后运行 | `async`, `timeout: 5000`, `error`, `is_interrupt`, `tool_use_id` |
| 5 | `UserPromptSubmit` | 当用户提交提示时运行，在 Claude 处理之前 | `async`, `timeout: 5000`, `prompt` |
| 6 | `Notification` | 当 Claude Code 发送通知时运行 | `async`, `timeout: 5000`, `notification_type`, `message`, `title` |
| 7 | `Stop` | 当 Claude Code 完成响应时运行 | `async`, `timeout: 5000`, `last_assistant_message`, `stop_hook_active` |
| 8 | `SubagentStart` | 当子代理任务开始时运行 | `async`, `timeout: 5000`, `agent_id`, `agent_type` |
| 9 | `SubagentStop` | 当子代理任务完成时运行 | `async`, `timeout: 5000`, `agent_id`, `agent_type`, `last_assistant_message`, `agent_transcript_path`, `stop_hook_active` |
| 10 | `PreCompact` | 在 Claude Code 即将运行 compact 操作之前运行 | `async`, `timeout: 5000`, `once`, `trigger`, `custom_instructions` |
| 11 | `PostCompact` | 在 Claude Code 完成 compact 操作后运行 | `async`, `timeout: 5000`, `trigger`, `compact_summary` |
| 12 | `SessionStart` | 当 Claude Code 开始新会话或恢复现有会话时运行 | `async`, `timeout: 5000`, `once`, `agent_type`, `model`, `source` |
| 13 | `SessionEnd` | 当 Claude Code 会话结束时运行 | `async`, `timeout: 5000`, `once`, `reason` |
| 14 | `Setup` | 当 Claude Code 运行 /setup 命令进行项目初始化时运行 | `async`, `timeout: 30000` |
| 15 | `TeammateIdle` | 当队友代理变为空闲时运行（实验性代理团队） | `async`, `timeout: 5000`, `teammate_name`, `team_name` |
| 16 | `TaskCompleted` | 当后台任务完成时运行（实验性代理团队） | `async`, `timeout: 5000`, `task_id`, `task_subject`, `task_description`, `teammate_name`, `team_name` |
| 17 | `ConfigChange` | 当会话期间配置文件发生变化时运行 | `async`, `timeout: 5000`, `file_path`, `source` |
| 18 | `WorktreeCreate` | 当代理 worktree 隔离为自定义 VCS 设置创建 worktrees 时运行 | `async`, `timeout: 5000`, `name` |
| 19 | `WorktreeRemove` | 当代理 worktree 隔离为自定义 VCS 拆除移除 worktrees 时运行 | `async`, `timeout: 5000`, `worktree_path` |
| 20 | `InstructionsLoaded` | 当 CLAUDE.md 或 `.claude/rules/*.md` 文件被加载到上下文中时运行 | `async`, `timeout: 5000`, `file_path`, `memory_type`, `load_reason`, `globs`, `trigger_file_path`, `parent_file_path` |
| 21 | `Elicitation` | 当 MCP 服务器在工具调用期间请求用户输入时运行 | `async`, `timeout: 5000`, `mcp_server_name`, `message`, `mode`, `url`, `elicitation_id`, `requested_schema` |
| 22 | `ElicitationResult` | 在用户响应 MCP 请求后、响应发送回服务器之前运行 | `async`, `timeout: 5000`, `mcp_server_name`, `action`, `content`, `mode`, `elicitation_id` |

> **注意：** Hooks 15-16（`TeammateIdle` 和 `TaskCompleted`）需要实验性代理团队功能。启动 Claude Code 时设置 `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` 以启用它们。

### 未在官方文档中列出

以下项目存在于 [Claude Code Changelog](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) 中，但**未列在**[官方 Hooks 参考](https://code.claude.com/docs/en/hooks)中：

| 项目 | 添加版本 | Changelog 参考 | 备注 |
|------|----------|-------------------|-------|
| `Setup` hook | [v2.1.10](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md#2110) | "Added new Setup hook event that can be triggered via `--init`, `--init-only`, or `--maintenance` CLI flags for repository setup and maintenance operations" | 未在官方 hooks 参考页面列出（页面列出了 21 个 hooks，Setup 未包含在内） |
| Agent frontmatter hooks | [v2.1.0](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md#210) | "Added hooks support to agent frontmatter, allowing agents to define PreToolUse, PostToolUse, and Stop hooks scoped to the agent's lifecycle" | Changelog 仅提及 3 个 hooks，但测试确认**6 个 hooks**实际上会在代理会话中触发：PreToolUse, PostToolUse, PermissionRequest, PostToolUseFailure, Stop, SubagentStop。并非所有 16 个 hooks 都受支持。 |

## 前置条件

在使用 hooks 之前，请确保你的系统已安装 **Python 3**。

### 必需软件

#### 所有平台（Windows、macOS、Linux）
- **Python 3**：运行 hook 脚本所需
- 验证安装：`python3 --version`

**安装说明：**
- **Windows**：从 [python.org](https://www.python.org/downloads/) 下载或通过 `winget install Python.Python.3` 安装
- **macOS**：通过 `brew install python3` 安装（需要 [Homebrew](https://brew.sh/)）
- **Linux**：通过 `sudo apt install python3`（Ubuntu/Debian）或 `sudo yum install python3`（RHEL/CentOS）安装

### 音频播放器（可选 - 自动检测）

hook 脚本会自动检测并使用适合你平台的音频播放器：

- **macOS**：使用 `afplay`（内置，无需安装）
- **Linux**：使用 `pulseaudio-utils` 中的 `paplay` - 通过 `sudo apt install pulseaudio-utils` 安装
- **Windows**：使用内置 `winsound` 模块（随 Python 附带）

### Hooks 如何执行

Hooks 在 `.claude/settings.json` 中配置为直接使用 Python 3 运行：

```json
{
  "type": "command",
  "command": "python3 .claude/hooks/scripts/hooks.py"
}
```

## 配置 Hooks（启用/禁用）

Hooks 可以在全局和单个级别轻松启用或禁用。

### 一次性禁用所有 Hooks

编辑 `.claude/settings.local.json` 并设置：
```json
{
  "disableAllHooks": true
}
```

**注意：** `.claude/settings.local.json` 文件被 git 忽略，因此每个用户可以配置自己的 hook 偏好设置，而不会影响团队在 `.claude/settings.json` 中的共享设置。

> **托管设置：** 如果管理员通过托管策略设置配置了 hooks，则在用户、项目或本地设置中设置的 `disableAllHooks` 无法禁用这些托管 hooks（已在 v2.1.49 中修复）。

### 禁用单个 Hooks

要进行精细控制，你可以通过编辑 hooks 配置文件来禁用特定的 hooks。

#### 配置文件

有两个用于管理单个 hooks 的配置文件：

1. **`.claude/hooks/config/hooks-config.json`** - 提交到 git 的共享/默认配置
2. **`.claude/hooks/config/hooks-config.local.json`** - 你的个人覆盖配置（git 忽略）

本地配置文件（`.local.json`）优先于共享配置，允许每个开发者自定义其 hook 行为而不影响团队。

#### 共享配置

编辑 `.claude/hooks/config/hooks-config.json` 以设置团队范围的默认值：

```json
{
  "disableLogging": false,
  "disablePreToolUseHook": false,
  "disablePermissionRequestHook": false,
  "disablePostToolUseHook": false,
  "disablePostToolUseFailureHook": false,
  "disableUserPromptSubmitHook": false,
  "disableNotificationHook": false,
  "disableStopHook": false,
  "disableSubagentStartHook": false,
  "disableSubagentStopHook": false,
  "disablePreCompactHook": false,
  "disablePostCompactHook": false,
  "disableElicitationHook": false,
  "disableElicitationResultHook": false,
  "disableSessionStartHook": false,
  "disableSessionEndHook": false,
  "disableSetupHook": false,
  "disableTeammateIdleHook": false,
  "disableTaskCompletedHook": false,
  "disableConfigChangeHook": false,
  "disableWorktreeCreateHook": false,
  "disableWorktreeRemoveHook": false,
  "disableInstructionsLoadedHook": false
}
```

**配置选项：**
- `disableLogging`：设置为 `true` 可禁用将 hook 事件记录到 `.claude/hooks/logs/hooks-log.jsonl`（有助于防止日志文件增长）

#### 本地配置（个人覆盖）

创建或编辑 `.claude/hooks/config/hooks-config.local.json` 以设置个人偏好：

```json
{
  "disableLogging": true,
  "disablePostToolUseHook": true,
  "disableSessionStartHook": true
}
```

在此示例中，日志记录已禁用，PostToolUse 和 SessionStart hooks 已在本地覆盖。所有其他 hooks 将使用共享配置值。

**注意：** 单个 hook 开关由 hook 脚本（`.claude/hooks/scripts/hooks.py`）检查。本地设置覆盖共享设置，如果 hook 被禁用，脚本将静默退出，不播放任何声音或执行 hook 逻辑。

### 文本转语音（TTS）
用于生成声音的网站：https://elevenlabs.io/
使用的声音：Samara X

## Agent Frontmatter Hooks

Claude Code 2.1.0 引入了对代理 frontmatter 文件中定义的代理特定 hooks 的支持。这些 hooks 仅在代理的生命周期内运行，并支持部分 hook 事件。

### 支持的代理 Hooks

代理 frontmatter hooks 支持 **6 个 hooks**（非全部 16 个）。Changelog 最初仅提及 3 个，但测试确认 6 个 hooks 实际上会在代理会话中触发：
- `PreToolUse`：在代理使用工具之前运行
- `PostToolUse`：在代理完成工具使用后运行
- `PermissionRequest`：当工具需要用户权限时运行
- `PostToolUseFailure`：在工具调用失败后运行
- `Stop`：在代理完成时运行
- `SubagentStop`：在子代理完成时运行

> **注意：** [v2.1.0 changelog](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md#210) 仅提及 3 个 hooks：*"Added hooks support to agent frontmatter, allowing agents to define PreToolUse, PostToolUse, and Stop hooks scoped to the agent's lifecycle"*。然而，使用 `claude-code-voice-hook-agent` 的测试确认 6 个 hooks 实际上会在代理会话中触发。其余 10 个 hooks（如 Notification、SessionStart、SessionEnd 等）不会在代理上下文中触发。
>
> **更新（2026 年 2 月）：** [官方 hooks 参考](https://code.claude.com/docs/en/hooks)现在声明 *"All hook events are supported"* 用于 skill/agent frontmatter hooks。这可能意味着支持已扩展到最初测试的 6 个 hooks 之外。建议重新测试以验证是否有其他 hooks 现在会在代理会话中触发。

### 代理声音文件夹

代理特定的声音存储在单独的文件夹中：
- `.claude/hooks/sounds/agent_pretooluse/`
- `.claude/hooks/sounds/agent_posttooluse/`
- `.claude/hooks/sounds/agent_permissionrequest/`
- `.claude/hooks/sounds/agent_posttoolusefailure/`
- `.claude/hooks/sounds/agent_stop/`
- `.claude/hooks/sounds/agent_subagentstop/`

### 创建带有 Hooks 的代理

1. 在 `.claude/agents/` 中创建代理定义文件：

```markdown
---
name: my-agent
description: 这个代理的功能描述
hooks:
  PreToolUse:
    - type: command
      command: python3 ${CLAUDE_PROJECT_DIR}/.claude/hooks/scripts/hooks.py --agent=my-agent
      timeout: 5000
      async: true
      statusMessage: PreToolUse
  PostToolUse:
    - type: command
      command: python3 ${CLAUDE_PROJECT_DIR}/.claude/hooks/scripts/hooks.py --agent=my-agent
      timeout: 5000
      async: true
      statusMessage: PostToolUse
  PermissionRequest:
    - type: command
      command: python3 ${CLAUDE_PROJECT_DIR}/.claude/hooks/scripts/hooks.py --agent=my-agent
      timeout: 5000
      async: true
      statusMessage: PermissionRequest
  PostToolUseFailure:
    - type: command
      command: python3 ${CLAUDE_PROJECT_DIR}/.claude/hooks/scripts/hooks.py --agent=my-agent
      timeout: 5000
      async: true
      statusMessage: PostToolUseFailure
  Stop:
    - type: command
      command: python3 ${CLAUDE_PROJECT_DIR}/.claude/hooks/scripts/hooks.py --agent=my-agent
      timeout: 5000
      async: true
      statusMessage: Stop
  SubagentStop:
    - type: command
      command: python3 ${CLAUDE_PROJECT_DIR}/.claude/hooks/scripts/hooks.py --agent=my-agent
      timeout: 5000
      async: true
      statusMessage: SubagentStop
---

你的代理指令写在这里...
```

2. 将声音文件添加到代理声音文件夹：
   - `agent_pretooluse/agent_pretooluse.wav`
   - `agent_posttooluse/agent_posttooluse.wav`
   - `agent_permissionrequest/agent_permissionrequest.wav`
   - `agent_posttoolusefailure/agent_posttoolusefailure.wav`
   - `agent_stop/agent_stop.wav`
   - `agent_subagentstop/agent_subagentstop.wav`

### 示例：Weather Fetcher Agent

有关配置了 hooks 的代理完整示例，请参阅 `.claude/agents/claude-code-voice-hook-agent.md`。

### Hook 选项：`once: true`

`once: true` 选项确保 hook 每个会话只运行一次：

```json
{
  "type": "command",
  "command": "python3 .claude/hooks/scripts/hooks.py",
  "timeout": 5000,
  "once": true
}
```

这对于 `SessionStart`、`SessionEnd` 和 `PreCompact` 等只应触发一次的 hooks 很有用。

> **注意：** `once` 选项**仅用于 skills，不适用于 agents**。它适用于基于设置的 hooks 和 skill frontmatter，但在 agent frontmatter hooks 中不受支持。

### Hook 选项：`async: true`

通过添加 `"async": true`，Hooks 可以在后台运行而不会阻塞 Claude Code 的执行：

```json
{
  "type": "command",
  "command": "python3 .claude/hooks/scripts/hooks.py",
  "timeout": 5000,
  "async": true
}
```

**何时使用 async hooks：**
- 日志记录和分析
- 通知和音效
- 任何不应减慢 Claude Code 的副作用

本项目对所有 hooks 使用 `async: true`，因为语音通知是不需要阻塞执行的副作用。`timeout` 指定异步 hook 在被终止之前可以运行多长时间。

### Hook 选项：`statusMessage`

`statusMessage` 字段设置在 hook 运行时向用户显示的自定义加载提示消息：

```json
{
  "type": "command",
  "command": "python3 .claude/hooks/scripts/hooks.py",
  "timeout": 5000,
  "async": true,
  "statusMessage": "PreToolUse"
}
```

本项目在所有 hooks 上将 `statusMessage` 设置为 hook 事件名称，因此加载提示会简要显示正在触发的 hook（例如 "PreToolUse"、"SessionStart"、"Stop"）。这对同步 hooks 最明显；对于异步 hooks，消息在 hook 在后台运行之前会短暂闪烁。

## Hook 类型

Claude Code 支持四种 hook 处理器类型。本项目对所有声音播放使用 `command` hooks。

### `type: "command"`（本项目使用）

运行 shell 命令。通过 stdin 接收 JSON 输入，通过退出码和 stdout 通信结果。

```json
{
  "type": "command",
  "command": "python3 .claude/hooks/scripts/hooks.py",
  "timeout": 5000,
  "async": true
}
```

### `type: "prompt"`

向 Claude 模型发送提示进行单轮评估。模型以 JSON 格式返回是/否决策（`{"ok": true/false, "reason": "..."}`）。适用于需要判断而非确定性规则的决策。

```json
{
  "type": "prompt",
  "prompt": "检查所有任务是否完成。$ARGUMENTS",
  "timeout": 30
}
```

**支持的事件：** PreToolUse, PostToolUse, PostToolUseFailure, PermissionRequest, UserPromptSubmit, Stop, SubagentStop, TaskCompleted。**仅命令事件（不支持 prompt/agent 类型）：** ConfigChange, Elicitation, ElicitationResult, InstructionsLoaded, Notification, PostCompact, PreCompact, SessionEnd, SessionStart, Setup, SubagentStart, TeammateIdle, WorktreeCreate, WorktreeRemove。

### `type: "agent"`

生成具有多轮工具访问权限（Read、Grep、Glob）的子代理来验证条件，然后返回决策。响应格式与 prompt hooks 相同。适用于验证需要检查实际文件或测试输出的情况。

```json
{
  "type": "agent",
  "prompt": "验证所有单元测试是否通过。$ARGUMENTS",
  "timeout": 120
}
```

### `type: "http"`（自 v2.1.63 起）

将 JSON POST 到 URL 并接收 JSON 响应，而不是运行 shell 命令。适用于与外部服务或 webhooks 集成。启用沙箱时，HTTP hooks 通过沙箱网络代理路由。

```json
{
  "type": "http",
  "url": "http://localhost:8080/hooks/pre-tool-use",
  "timeout": 30,
  "headers": {
    "Authorization": "Bearer $MY_TOKEN"
  },
  "allowedEnvVars": ["MY_TOKEN"]
}
```

**不支持：** ConfigChange, Elicitation, ElicitationResult, InstructionsLoaded, Notification, PostCompact, PreCompact, SessionEnd, SessionStart, Setup, SubagentStart, TeammateIdle, WorktreeCreate, WorktreeRemove（仅命令事件）。Headers 支持使用 `$VAR_NAME` 进行环境变量插值，但仅限于 `allowedEnvVars` 中明确列出的变量。

## 环境变量

Claude Code 向 hook 脚本提供这些环境变量：

| 变量 | 可用性 | 描述 |
|----------|-------------|-------------|
| `$CLAUDE_PROJECT_DIR` | 所有 hooks | 项目根目录。对于带空格的路径，请用引号包裹 |
| `$CLAUDE_ENV_FILE` | 仅 SessionStart | 用于为后续 Bash 命令持久化环境变量的文件路径。使用追加（`>>`）以保留来自其他 hooks 的变量 |
| `${CLAUDE_PLUGIN_ROOT}` | 插件 hooks | 插件的根目录，用于与插件捆绑的脚本 |
| `$CLAUDE_CODE_REMOTE` | 所有 hooks | 在远程 web 环境中设置为 `"true"`，在本地 CLI 中不设置 |
| `${CLAUDE_SKILL_DIR}` | Skill hooks | Skill 自身的目录，用于与 skill 捆绑的脚本（自 v2.1.69 起） |
| `CLAUDE_CODE_SESSIONEND_HOOKS_TIMEOUT_MS` | SessionEnd hooks | 以毫秒为单位覆盖 SessionEnd hook 超时。在 v2.1.74 之前，SessionEnd hooks 无论配置的 `timeout` 如何都会在 1.5 秒后被终止。现在遵循 hook 的 `timeout` 值，或如果设置则使用此环境变量（自 v2.1.74 起） |
| `session_id`（通过 stdin JSON） | 所有 hooks | 当前会话 ID，作为 stdin 上的 JSON 输入的一部分接收（非环境变量） |

### 通用输入字段（stdin JSON）

每个 hook 在 stdin 上接收一个 JSON 对象，包含这些通用字段，以及上面选项列中列出的任何 hook 特定字段：

| 字段 | 类型 | 描述 |
|-------|------|-------------|
| `hook_event_name` | string | 触发的 hook 事件名称（例如 `"PreToolUse"`、`"Stop"`） |
| `session_id` | string | 当前会话标识符 |
| `transcript_path` | string | 对话记录 JSON 文件的路径 |
| `cwd` | string | 当前工作目录 |
| `permission_mode` | string | 当前权限模式：`default`、`plan`、`acceptEdits`、`dontAsk` 或 `bypassPermissions` |
| `agent_id` | string | 唯一的子代理标识符。当 hook 在子代理上下文中触发时存在（自 v2.1.69 起） |
| `agent_type` | string | 代理类型名称（例如 `Bash`、`Explore`、`Plan` 或自定义）。使用 `--agent <name>` 标志或在子代理内部时存在（自 v2.1.69 起） |

> **注意：** Hook 特定字段（例如 PreToolUse 的 `tool_name`，Stop 的 `last_assistant_message`）在上面的 [Hook 事件概览](#hook-事件概览---官方-22-个-hooks)表的选项列中列出。

## Hooks 管理命令

Claude Code 提供内置命令用于管理 hooks：

- **`/hooks`** — 交互式 hook 管理 UI。无需编辑 JSON 文件即可查看、添加和删除 hooks。Hooks 按来源标记：`[User]`、`[Project]`、`[Local]`、`[Plugin]`。你也可以从此菜单切换 `disableAllHooks`。
- **`claude hooks reload`** — 无需重启会话即可重新加载 hooks 配置。编辑设置文件后很有用（自 v2.0.47 起）。

## MCP 工具匹配器

对于 `PreToolUse`、`PostToolUse` 和 `PermissionRequest` hooks，你可以使用模式 `mcp__<server>__<tool>` 匹配 MCP（模型上下文协议）工具：

```json
{
  "hooks": {
    "PreToolUse": [{
      "matcher": "mcp__memory__.*",
      "hooks": [{ "type": "command", "command": "echo 'MCP memory tool used'" }]
    }]
  }
}
```

支持完整的正则表达式：`mcp__memory__.*`（memory 服务器的所有工具），`mcp__.*__write.*`（任何服务器的任何写入工具）。

### 单 Hook 匹配器参考

匹配器过滤哪些事件触发 hook。并非所有 hooks 都支持匹配器 — 不支持匹配器的 hooks 总是会触发。

| Hook | 匹配器字段 | 可能的值 | 示例 |
|------|--------------|-----------------|---------|
| `PreToolUse` | `tool_name` | 任何工具名称：`Bash`、`Read`、`Edit`、`Write`、`Glob`、`Grep`、`mcp__*` | `"matcher": "Bash"` |
| `PermissionRequest` | `tool_name` | 与 PreToolUse 相同 | `"matcher": "mcp__memory__.*"` |
| `PostToolUse` | `tool_name` | 与 PreToolUse 相同 | `"matcher": "Write"` |
| `PostToolUseFailure` | `tool_name` | 与 PreToolUse 相同 | `"matcher": "Bash"` |
| `Notification` | `notification_type` | `permission_prompt`、`idle_prompt`、`auth_success`、`elicitation_dialog` | `"matcher": "permission_prompt"` |
| `SubagentStart` | `agent_type` | `Bash`、`Explore`、`Plan` 或自定义代理名称 | `"matcher": "Bash"` |
| `SubagentStop` | `agent_type` | `Bash`、`Explore`、`Plan` 或自定义代理名称 | `"matcher": "Bash"` |
| `SessionStart` | `source` | `startup`、`resume`、`clear`、`compact` | `"matcher": "startup"` |
| `SessionEnd` | `reason` | `clear`、`logout`、`prompt_input_exit`、`bypass_permissions_disabled`、`other` | `"matcher": "logout"` |
| `PreCompact` | `trigger` | `manual`、`auto` | `"matcher": "auto"` |
| `PostCompact` | `trigger` | `manual`、`auto` | `"matcher": "manual"` |
| `Elicitation` | `mcp_server_name` | MCP 服务器名称 | `"matcher": "my-mcp-server"` |
| `ElicitationResult` | `mcp_server_name` | MCP 服务器名称 | `"matcher": "my-mcp-server"` |
| `ConfigChange` | `source` | `user_settings`、`project_settings`、`local_settings`、`policy_settings`、`skills` | `"matcher": "project_settings"` |
| `UserPromptSubmit` | — | 不支持匹配器 | 总是触发 |
| `Stop` | — | 不支持匹配器 | 总是触发 |
| `TeammateIdle` | — | 不支持匹配器 | 总是触发 |
| `TaskCompleted` | — | 不支持匹配器 | 总是触发 |
| `WorktreeCreate` | — | 不支持匹配器 | 总是触发 |
| `WorktreeRemove` | — | 不支持匹配器 | 总是触发 |
| `InstructionsLoaded` | — | 不支持匹配器 | 总是触发 |
| `Setup` | — | 不支持匹配器 | 总是触发 |

## 已知问题与解决方法

### Agent Stop Hook Bug（SubagentStop vs Stop）

**Bug 报告：** [GitHub Issue #19220](https://github.com/anthropics/claude-code/issues/19220)

**问题：** 当在代理的 frontmatter 中定义 `Stop` hook 时，传递给 hook 脚本的 `hook_event_name` 是 `"SubagentStop"` 而不是 `"Stop"`。这与官方文档相矛盾，并且与其他代理 hooks（`PreToolUse` 和 `PostToolUse`）的一致性不符，后者正确传递了它们配置的名称。

| Hook | 定义为 | 接收为 | 状态 |
|------|------------|-------------|--------|
| PreToolUse | `PreToolUse:` | `"PreToolUse"` | ✅ 正确 |
| PostToolUse | `PostToolUse:` | `"PostToolUse"` | ✅ 正确 |
| Stop | `Stop:` | `"SubagentStop"` | ❌ 不一致 |

**状态：** [官方 hooks 参考](https://code.claude.com/docs/en/hooks#hooks-in-skills-and-agents)现在将此记录为预期行为：*"For subagents, Stop hooks are automatically converted to SubagentStop since that is the event that fires when a subagent completes."* 本项目通过 `hooks.py` 中的 `AGENT_HOOK_SOUND_MAP` 处理此问题，该映射有一个单独的 `SubagentStop` 条目映射到 `agent_subagentstop` 声音文件夹。

### PreToolUse 决策控制弃用

`PreToolUse` hook 以前使用顶级 `decision` 和 `reason` 字段来阻止工具调用。这些现在已**弃用**。改用 `hookSpecificOutput.permissionDecision` 和 `hookSpecificOutput.permissionDecisionReason`：

| 已弃用 | 当前 |
|-----------|---------|
| `"decision": "approve"` | `"hookSpecificOutput": { "permissionDecision": "allow" }` |
| `"decision": "block"` | `"hookSpecificOutput": { "permissionDecision": "deny" }` |

这不影响本项目，因为 `hooks.py` 使用异步声音播放，不使用决策控制。

## 决策控制模式

不同的 hooks 使用不同的输出模式来阻止或控制执行。本项目不使用决策控制（所有 hooks 都是异步声音播放），但供参考：

| Hook(s) | 控制方法 | 值 |
|---------|---------------|--------|
| PreToolUse | `hookSpecificOutput.permissionDecision` | `allow`、`deny`、`ask` |
| PreToolUse | `hookSpecificOutput.autoAllow` | `true` — 自动批准此工具的未来使用（自 v2.0.76 起） |
| PermissionRequest | `hookSpecificOutput.decision.behavior` | `allow`、`deny` |
| PostToolUse, PostToolUseFailure, Stop, SubagentStop, ConfigChange | 顶级 `decision` | `block` |
| TeammateIdle, TaskCompleted | `continue` + 退出码 2 | `{"continue": false, "stopReason": "..."}` — JSON 决策控制添加于 v2.1.70 |
| UserPromptSubmit | 可修改 `prompt` 字段 | 通过 stdout 返回修改后的提示 |
| WorktreeCreate | 非零退出 + stdout 路径 | 非零退出导致创建失败；stdout 提供 worktree 路径 |
| Elicitation | `hookSpecificOutput.action` + `hookSpecificOutput.content` | `accept`、`decline`、`cancel` — 控制 MCP 请求响应 |
| ElicitationResult | `hookSpecificOutput.action` + `hookSpecificOutput.content` | `accept`、`decline`、`cancel` — 在发送到服务器之前覆盖用户响应 |

### 通用 JSON 输出字段

所有 hooks 都可以通过 stdout JSON 返回这些字段：

| 字段 | 类型 | 描述 |
|-------|------|-------------|
| `continue` | bool | 如果为 `false`，完全停止 Claude |
| `stopReason` | string | 当 `continue` 为 false 时显示的消息 |
| `suppressOutput` | bool | 在详细模式下隐藏 stdout |
| `systemMessage` | string | 向用户显示的警告消息 |
| `additionalContext` | string | 添加到 Claude 对话的上下文 |

## Hook 去重与外部更改

- **Hook 去重：** 在多个设置位置定义的相同 hook 处理器仅并行运行一次，防止重复执行。
- **外部更改检测：** 当 hooks 在活动会话期间被外部修改（例如，通过另一个进程编辑设置文件）时，Claude Code 会发出警告。
