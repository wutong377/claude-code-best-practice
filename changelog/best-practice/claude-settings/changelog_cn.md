# 设置报告 — 变更日志历史

## 状态说明

| 状态 | 含义 |
|--------|---------|
| ✅ `COMPLETE (reason)` | 操作已执行并成功解决 |
| ❌ `INVALID (reason)` | 发现不正确、不适用或有意为之 |
| ✋ `ON HOLD (reason)` | 操作推迟 — 等待外部依赖或用户决策 |

---

## [2026-03-05 06:18 AM PKT] Claude Code v2.1.69

| # | 优先级 | 类型 | 操作 | 状态 |
|---|----------|------|--------|--------|
| 1 | 高 | 缺失设置 | 添加 13 个非钩子缺失设置键（`$schema`、`availableModels`、`fastModePerSessionOptIn`、`teammateMode`、`prefersReducedMotion`、`sandbox.filesystem.*`、`sandbox.network.allowManagedDomainsOnly`、`sandbox.enableWeakerNetworkIsolation`、`allowManagedMcpServersOnly`、`blockedMarketplaces`、`includeGitInstructions`、`pluginTrustMessage`、`fileSuggestion` 表条目） | ✅ 完成（已添加到报告） |
| 2 | 高 | 缺失环境变量 | 添加缺失的环境变量，包括 `CLAUDE_CODE_DISABLE_ADAPTIVE_THINKING`、`CLAUDE_CODE_DISABLE_1M_CONTEXT`、`CLAUDE_CODE_ACCOUNT_UUID`、`CLAUDE_CODE_DISABLE_GIT_INSTRUCTIONS`、`ENABLE_CLAUDEAI_MCP_SERVERS` 等 | ✅ 完成（已添加 13 个缺失环境变量到报告） |
| 3 | 高 | Effort 默认值 | 更新 effort 级别默认值从 "High" 到 "Medium"（针对 Max/Team 订阅者）；添加 Sonnet 4.6 支持（v2.1.68 变更） | ✅ 完成（已更新默认值并添加 Sonnet 说明） |
| 4 | 中 | 设置层级 | 通过 macOS plist/Windows 注册表添加托管设置（v2.1.61/v2.1.69）；记录跨作用域的数组合并行为 | ✅ 完成（已添加 plist/注册表和合并说明） |
| 5 | 中 | 沙箱文件系统 | 添加 `sandbox.filesystem.allowWrite`、`denyWrite`、`denyRead` 及路径前缀语义（`//`、`~/`、`/`、`./`） | ✅ 完成（已添加到沙箱表） |
| 6 | 中 | 权限语法 | 添加 `Agent(name)` 权限模式；记录 `MCP(server:tool)` 语法形式 | ✅ 完成（已添加到工具语法表） |
| 7 | 中 | 插件缺口 | 添加 `blockedMarketplaces`、`pluginTrustMessage` | ✅ 完成（已添加到插件表） |
| 8 | 中 | 模型配置 | 添加 `availableModels` 设置 | ✅ 完成（已添加到通用设置表） |
| 9 | 中 | 可疑键 | 验证 `sandbox.network.deniedDomains`、`sandbox.ignoreViolations`、`pluginConfigs` — 出现在报告中但不在官方文档中 | ✋ 暂缓（保留在报告中待验证） |
| 10 | 低 | 标题计数 | 更新标题从 "38 settings and 84 env vars" 以反映实际数量（约 55+ 设置，约 110+ 环境变量） | ✅ 完成（已更新标题） |
| 11 | 低 | CLAUDE.md 同步 | 更新 CLAUDE.md 配置层级（添加托管/CLI/用户级别） | ✋ 暂缓（等待用户批准） |
| 12 | 低 | 示例更新 | 更新快速参考示例，添加 `$schema`、沙箱文件系统、`Agent(*)`，移除钩子示例 | ✅ 完成（已更新示例） |
| 13 | 中 | 钩子重定向 | 用重定向到 claude-code-hooks 仓库替换钩子部分 | ✅ 完成（钩子已外部化到专门仓库） |

---

## [2026-03-07 02:17 PM PKT] Claude Code v2.1.71

| # | 优先级 | 类型 | 操作 | 状态 |
|---|----------|------|--------|--------|
| 1 | 高 | 行为变更 | 修复 `teammateMode`：类型 `boolean` → `string`，默认值 `false` → `"auto"`，描述 → "Agent team display: auto, in-process, tmux" | ✅ 完成（已更新类型、默认值和描述） |
| 2 | 高 | 新设置 | 在权限表中添加 `allowManagedPermissionRulesOnly`（布尔值，仅托管） | ✅ 完成（已添加到权限键表） |
| 3 | 高 | 缺失环境变量 | 添加约 31 个缺失环境变量，包括已确认的（`CLAUDE_CODE_MAX_OUTPUT_TOKENS`、`CLAUDE_CODE_DISABLE_FAST_MODE`、`CLAUDE_CODE_DISABLE_AUTO_MEMORY`、`CLAUDE_CODE_USER_EMAIL`、`CLAUDE_CODE_ORGANIZATION_UUID`、`CLAUDE_CONFIG_DIR`）和代理报告的（Foundry、Bedrock、mTLS、shell prefix 等） | ✅ 完成（已添加 31 个环境变量到表） |
| 4 | 中 | 默认值变更 | 修复 `plansDirectory` 默认值从 `.claude/plans/` 到 `~/.claude/plans` | ✅ 完成（已更新默认值） |
| 5 | 中 | 描述变更 | 修复 `sandbox.enableWeakerNetworkIsolation` 描述为 "（仅 macOS）允许访问系统 TLS 信任；降低安全性" | ✅ 完成（已更新描述） |
| 6 | 中 | 作用域修复 | 修复 `extraKnownMarketplaces` 作用域从 "Any" 到 "Project" | ✅ 完成（已更新作用域和描述） |
| 7 | 中 | 边界违规 | 在 `claude-cli-startup-flags.md` 中用跨引用到设置报告替换 `CLAUDE_CODE_EFFORT_LEVEL` | ✅ 完成（已用链接替换） |
| 8 | 中 | 版本徽章 | 更新报告版本从 v2.1.69 到 v2.1.71 | ✅ 完成（已更新徽章和标题） |
| 9 | 低 | 可疑键 | 验证 `skipWebFetchPreflight`、`sandbox.ignoreViolations`、`sandbox.network.deniedDomains`、`skippedMarketplaces`、`skippedPlugins`、`pluginConfigs` | ✋ 暂缓（保留在报告中待验证 — 源自 2026-03-05） |
| 10 | 低 | CLAUDE.md 同步 | 更新 CLAUDE.md 配置层级（3 级 → 5+ 级） | ✅ 完成（已更新为带托管层的 5 级层级） |

---

## [2026-03-12 12:23 PM PKT] Claude Code v2.1.74

| # | 优先级 | 类型 | 操作 | 状态 |
|---|----------|------|--------|--------|
| 1 | 高 | 行为变更 | 修复 `dontAsk` 权限模式描述："Auto-accept all tools" → "Auto-denies tools unless pre-approved via `/permissions` or `permissions.allow` rules" | ✅ 完成（根据官方权限文档更正描述） |
| 2 | 高 | 新设置 | 在模型配置部分添加 `modelOverrides`（对象，将 Anthropic 模型 ID 映射到提供商特定 ID，如 Bedrock ARN） | ✅ 完成（已添加示例和描述） |
| 3 | 高 | 新设置 | 在仅托管设置列表中添加 `allow_remote_sessions`（布尔值，默认 `true`，控制远程控制/web 会话访问） | ✅ 完成（已添加到权限键表） |
| 4 | 高 | 默认值变更 | 根据官方文档将 `$schema` URL 从 `https://www.schemastore.org/...` 修复为 `https://json.schemastore.org/...` | ✅ 完成（已更新描述、示例和来源） |
| 5 | 中 | 描述变更 | 修复 `ANTHROPIC_CUSTOM_HEADERS` 格式描述从 "JSON string" 到 "Name: Value format, newline-separated" | ✅ 完成（根据官方文档更新描述） |
| 6 | 中 | 未验证模式 | `askEdits` 和 `viewOnly` 权限模式不在官方文档中 — 仅记录了 5 种模式（default、acceptEdits、plan、dontAsk、bypassPermissions） | ✅ 完成（在表中标记为 "not in official docs — unverified"） |
| 7 | 中 | 缺失环境变量 | 添加 `CLAUDE_CODE_SESSIONEND_HOOKS_TIMEOUT_MS`、`CLAUDE_CODE_DISABLE_FEEDBACK_SURVEY`、`CLAUDE_CODE_DISABLE_TERMINAL_TITLE`、`CLAUDE_CODE_IDE_SKIP_AUTO_INSTALL`、`CLAUDE_CODE_OTEL_HEADERS_HELPER_DEBOUNCE_MS` | ✅ 完成（已添加 5 个环境变量加上 `CLAUDE_CODE_OTEL_HEADERS_HELPER_DEBOUNCE_MS`） |
| 8 | 中 | 新设置 | 在核心配置中添加 `autoMemoryDirectory`（字符串，自定义自动记忆目录）— 版本不确定（代理有分歧：v2.1.68 vs v2.1.74），不在设置页面 | ✅ 完成（已添加在 plansDirectory 附近 — 版本未解决） |
| 9 | 低 | 可疑键 | 验证 `skipWebFetchPreflight`、`sandbox.ignoreViolations`、`sandbox.network.deniedDomains`、`skippedMarketplaces`、`skippedPlugins`、`pluginConfigs` — 仍不在官方文档中 | ✋ 暂缓（保留在报告中待验证 — 源自 2026-03-05） |
| 10 | 低 | 缺失环境变量 | 添加 `CLAUDE_CODE_SUBAGENT_MODEL` 到环境变量表（已在模型环境示例块中但缺失于表） | ✅ 完成（已添加到环境变量表） |
| 11 | 低 | 示例更新 | 更新快速参考示例以包含 `modelOverrides` 和更正的 `$schema` URL | ✅ 完成（示例已更新两者） |

---

## [2026-03-14 01:35 AM PKT] Claude Code v2.1.75

| # | 优先级 | 类型 | 操作 | 状态 |
|---|----------|------|--------|--------|
| 1 | 高 | 设置层级 | 重构以匹配官方 5 级层级：托管 (#1) > CLI 参数 > 本地 > 项目 > 用户。移除 `~/.claude/settings.local.json` 行。添加托管层内部优先级（server-managed > MDM > file > HKCU）。注明托管"不能被任何其他级别覆盖，包括 CLI 参数" | ✅ 完成（将表重构为 5 级，托管为 #1，添加交付方式、内部优先级和文件路径） |
| 2 | 高 | 行为变更 | 修复 `availableModels` 描述：从复杂对象数组（`title`/`modelId`/`effortOptions`）改为简单字符串数组 `["sonnet", "haiku"]`，根据官方文档 | ✅ 完成（已更新描述以匹配官方文档格式） |
| 3 | 高 | 行为变更 | 添加 `cleanupPeriodDays` `0` 值行为："Setting to `0` deletes all existing transcripts at startup and disables session persistence entirely" | ✅ 完成（已添加 0 值行为到描述） |
| 4 | 高 | 权限语法 | 在权限部分添加评估顺序说明："Rules are evaluated in order: deny rules first, then ask, then allow. The first matching rule wins." | ✅ 完成（已在 Bash 通配符注释前添加评估顺序） |
| 5 | 中 | 描述变更 | 添加 `autoMemoryDirectory` 作用域限制："Not accepted in project settings (`.claude/settings.json`). Accepted from policy, local, and user settings" | ✅ 完成（已添加作用域限制到描述） |
| 6 | 中 | 描述变更 | 添加 `permissions.defaultMode` 远程环境说明：只有 `acceptEdits` 和 `plan` 在远程环境中被支持（v2.1.70） | ✅ 完成（已添加远程限制到描述） |
| 7 | 中 | 模型配置 | 添加 Opus 4.6 1M 上下文默认说明：从 v2.1.75 起，1M 上下文是 Max/Team/Enterprise 计划的默认值 | ✅ 完成（已添加到 Effort Level 说明） |
| 8 | 中 | 设置层级 | 添加 Windows 托管路径说明：v2.1.75 移除了已弃用的 `C:\\ProgramData\\ClaudeCode\\` 回退 — 使用 `C:\\Program Files\\ClaudeCode\\managed-settings.json` | ✅ 完成（已在层级部分添加弃用说明） |
| 9 | 中 | 显示与用户体验 | 添加 `fileSuggestion` stdin JSON 格式（`{"query": "..."}`）和 15 路径输出限制详情 | ✅ 完成（已在文件建议部分添加 stdin 格式和输出限制） |
| 10 | 中 | 设置层级 | 根据官方文档将数组合并说明从 "merged" 更新为 "concatenated and deduplicated" | ✅ 完成（已在层级 Important 部分更新措辞） |
| 11 | 低 | 可疑键 | `sandbox.ignoreViolations`、`sandbox.network.deniedDomains` 仍不在官方文档或 JSON schema 顶层 | ✋ 暂缓（保留在报告中待验证 — 源自 2026-03-05） |
| 12 | 低 | 可疑键 | `skipWebFetchPreflight`、`skippedMarketplaces`、`skippedPlugins`、`pluginConfigs` — 已在 JSON schema 中确认但不在官方设置页面 | ✋ 暂缓（保留在报告中 — schema 有效，源自 2026-03-05） |

---

## [2026-03-15 12:52 PM PKT] Claude Code v2.1.76

| # | 优先级 | 类型 | 操作 | 状态 |
|---|----------|------|--------|--------|
| 1 | 高 | 新设置 | 在通用设置或模型配置中添加 `effortLevel` — 跨会话持久化 effort 级别（`"low"`、`"medium"`、`"high"`）。已在官方设置页面确认 | ✋ 暂缓（等待用户批准） |
| 2 | 高 | 新设置 | 添加工作树设置部分，包含 `worktree.sparsePaths`（数组，稀疏检出锥模式）和 `worktree.symlinkDirectories`（数组，符号链接目录以避免重复）。已在官方设置页面确认 | ✋ 暂缓（等待用户批准） |
| 3 | 高 | 新设置 | 在通用设置中添加 `feedbackSurveyRate` — 会话质量调查概率（0-1）。已在官方设置页面确认 | ✋ 暂缓（等待用户批准） |
| 4 | 高 | 缺失环境变量 | 添加 20 个缺失环境变量到表：`CLAUDE_CODE_AUTO_COMPACT_WINDOW`、`CLAUDE_CODE_ENABLE_PROMPT_SUGGESTION`、`CLAUDE_CODE_PLAN_MODE_REQUIRED`、`CLAUDE_CODE_TEAM_NAME`、`CLAUDE_CODE_TASK_LIST_ID`、`CLAUDE_ENV_FILE`、`FORCE_AUTOUPDATE_PLUGINS`、`HTTP_PROXY`、`HTTPS_PROXY`、`NO_PROXY`、`MCP_TOOL_TIMEOUT`、`MCP_CLIENT_SECRET`、`MCP_OAUTH_CALLBACK_PORT`、`IS_DEMO`、`SLASH_COMMAND_TOOL_CHAR_BUDGET`、`VERTEX_REGION_CLAUDE_3_5_HAIKU`、`VERTEX_REGION_CLAUDE_3_7_SONNET`、`VERTEX_REGION_CLAUDE_4_0_OPUS`、`VERTEX_REGION_CLAUDE_4_0_SONNET`、`VERTEX_REGION_CLAUDE_4_1_OPUS`。已在官方 /en/env-vars 页面确认 | ✋ 暂缓（等待用户批准） |
| 5 | 高 | 缺失环境变量 | 将 `ANTHROPIC_DEFAULT_OPUS_MODEL`、`ANTHROPIC_DEFAULT_SONNET_MODEL`、`MAX_THINKING_TOKENS` 从仅代码块移至通用环境变量表 | ✋ 暂缓（等待用户批准） |
| 6 | 高 | 损坏链接 | 修复 `https://claudelog.com/configuration/` — 返回 ECONNREFUSED。移除或替换为可用源 | ✋ 暂缓（等待用户批准） |
| 7 | 中 | 描述变更 | 更新 `cleanupPeriodDays` 描述添加："hooks receive an empty `transcript_path`" 当设置为 0 时。根据官方文档 | ✋ 暂缓（等待用户批准） |
| 8 | 中 | 未验证环境变量 | 标记 7 个在报告中但不在官方文档中的环境变量为未验证：`CLAUDE_CODE_DISABLE_MCP`、`CLAUDE_CODE_DISABLE_TOOLS`、`CLAUDE_CODE_HIDE_ACCOUNT_INFO`、`CLAUDE_CODE_MAX_TURNS`、`CLAUDE_CODE_PROMPT_CACHING_ENABLED`、`CLAUDE_CODE_SKIP_SETTINGS_SETUP`、`DISABLE_NON_ESSENTIAL_MODEL_CALLS` | ✋ 暂缓（等待用户批准） |
| 9 | 中 | 新来源 | 添加 `https://code.claude.com/docs/en/env-vars` 到来源部分 — 官方环境变量参考页面 | ✋ 暂缓（等待用户批准） |
| 10 | 中 | 示例更新 | 更新快速参考示例以包含 `effortLevel` 和 `worktree` 设置 | ✋ 暂缓（等待用户批准） |
| 11 | 低 | 可疑键 | `sandbox.ignoreViolations`、`sandbox.network.deniedDomains` 仍不在官方文档沙箱表 | ✋ 暂缓（保留在报告中待验证 — 源自 2026-03-05） |
| 12 | 低 | 可疑键 | `skipWebFetchPreflight`、`skippedMarketplaces`、`skippedPlugins`、`pluginConfigs` — 仍在 JSON schema 中但不在官方设置页面 | ✋ 暂缓（保留在报告中 — schema 有效，源自 2026-03-05） |

---

## [2026-03-15 01:10 PM PKT] Claude Code v2.1.76

| # | 优先级 | 类型 | 操作 | 状态 |
|---|----------|------|--------|--------|
| 1 | 高 | 新设置 | 在模型配置中添加 `effortLevel` — 跨会话持久化 effort 级别（`"low"`、`"medium"`、`"high"`）。还添加了 `/effort` 命令到有用命令部分，更新了 Effort Level 操作方法部分 | ✅ 完成（已添加到模型覆盖表，更新操作方法，添加 /effort 命令） |
| 2 | 高 | 新设置 | 添加工作树设置部分，包含 `worktree.sparsePaths`（数组，稀疏检出锥模式）和 `worktree.symlinkDirectories`（数组，符号链接目录以避免重复） | ✅ 完成（在核心配置中新建工作树设置子部分，含表和示例） |
| 3 | 高 | 新设置 | 在通用设置中添加 `feedbackSurveyRate` — 会话质量调查概率（0-1） | ✅ 完成（已添加到通用设置表） |
| 4 | 高 | 缺失环境变量 | 添加 23 个缺失环境变量到表（20 个真正新的 + 3 个从仅代码块） | ✅ 完成（已添加全部 23 个环境变量到通用环境变量表） |
| 5 | 高 | 损坏链接 | 上次运行标记 `https://claudelog.com/configuration/` 为 ECONNREFUSED — 现在成功加载 | ✅ 完成（链接已恢复，无需操作） |
| 6 | 中 | 权限语法 | 添加 Read/Edit gitignore 风格路径模式（`//path`、`~/path`、`/path`、`./path`）、词边界通配符详情和旧版 `:*` 弃用说明 | ✅ 完成（已添加路径模式表、词边界说明和 `:*` 弃用） |
| 7 | 中 | 描述变更 | 更新 `cleanupPeriodDays` 添加 "hooks receive an empty `transcript_path`" 当设置为 0 时 | ✅ 完成（已添加到描述） |
| 8 | 中 | 未验证环境变量 | 标记 7 个不在官方文档中的环境变量为未验证 | ✅ 完成（已添加 "not in official docs — unverified" 标记） |
| 9 | 中 | 新来源 | 添加 `https://code.claude.com/docs/en/env-vars` 和 `https://code.claude.com/docs/en/permissions` 到来源部分 | ✅ 完成（已添加两个 URL） |
| 10 | 中 | 示例更新 | 更新快速参考示例以包含 `effortLevel` 和 `worktree` 设置 | ✅ 完成（已添加 effortLevel 和 worktree 块到示例） |
| 11 | 低 | 可疑键 | `sandbox.ignoreViolations`、`sandbox.network.deniedDomains` 仍不在官方文档沙箱表 | ✋ 暂缓（保留在报告中待验证 — 源自 2026-03-05） |
| 12 | 低 | 可疑键 | `skipWebFetchPreflight`、`skippedMarketplaces`、`skippedPlugins`、`pluginConfigs` — 仍在 JSON schema 中但不在官方设置页面 | ✋ 暂缓（保留在报告中 — schema 有效，源自 2026-03-05） |

---

## [2026-03-17 12:54 PM PKT] Claude Code v2.1.77

| # | 优先级 | 类型 | 操作 | 状态 |
|---|----------|------|--------|--------|
| 1 | 高 | 新设置 | 在沙箱设置表中添加 `sandbox.filesystem.allowRead` — 在 `denyRead` 区域内重新允许读取访问（数组，默认 `[]`）。在 v2.1.77 变更日志中确认 | ✅ 完成（已添加到沙箱设置表 denyRead 行之后） |
| 2 | 高 | 描述变更 | 更新 `CLAUDE_CODE_MAX_OUTPUT_TOKENS` 描述：Opus 4.6 默认值增加到 64k，Opus 4.6 和 Sonnet 4.6 上限增加到 128k（v2.1.77 变更日志） | ✅ 完成（描述已更新为模型特定默认值和上限） |
| 3 | 高 | 缺失环境变量 | 添加 `CLAUDECODE` 到通用环境变量表 — 在派生的 shell 环境中设置为 `1`。在官方 /en/env-vars 页面确认 | ✅ 完成（已添加到环境变量表） |
| 4 | 高 | 缺失环境变量 | 添加 `CLAUDE_CODE_SKIP_FAST_MODE_NETWORK_ERRORS` 到通用环境变量表 — 当组织状态检查失败时允许快速模式。在官方 /en/env-vars 页面确认 | ✅ 完成（已添加到环境变量表） |
| 5 | 中 | 环境变量表 | 将 `ANTHROPIC_MODEL` 和 `ANTHROPIC_DEFAULT_HAIKU_MODEL` 从仅代码块移至通用环境变量表。两者都在官方 /en/env-vars 页面确认 | ✅ 完成（已添加两者到环境变量表，靠近其他 ANTHROPIC_ 变量） |
| 6 | 中 | 可疑键升级 | `sandbox.network.deniedDomains` — 连续 8 次暂缓运行（自 2026-03-05 起）。不在官方文档页面或 JSON schema。根据规则 10B：标记为 "not in official docs — unverified" | ✅ 完成（已添加未验证注释到描述） |
| 7 | 中 | 可疑键升级 | `allow_remote_sessions` — 不在官方文档页面或 JSON schema。标记为 "not in official docs — unverified" | ✅ 完成（已添加未验证注释到描述） |
| 8 | 低 | 可疑键解决 | `sandbox.ignoreViolations` — 连续 8 次暂缓运行。已在 JSON schema 中确认。注释："in JSON schema, not on official settings page" | ✅ 完成（已添加 schema 注释到描述） |
| 9 | 低 | 可疑键解决 | `skipWebFetchPreflight`、`skippedMarketplaces`、`skippedPlugins`、`pluginConfigs` — 连续 8 次暂缓运行。全部在 JSON schema 中确认。注释："in JSON schema, not on official settings page" | ✅ 完成（已添加 schema 注释到全部 4 个描述） |
| 10 | 低 | 标题计数 | 更新标题环境变量计数从 "160+" 到 "100+" — 实际表有 97 个环境变量 | ✅ 完成（标题已更新为 "100+ environment variables"，版本更新为 v2.1.77） |

---

## [2026-03-18 11:53 PM PKT] Claude Code v2.1.78

| # | 优先级 | 类型 | 操作 | 状态 |
|---|----------|------|--------|--------|
| 1 | 高 | 缺失设置 | 在通用设置表中添加 `voiceEnabled` — 启用按键通话语音听写（布尔值，由 `/voice` 写入，需要 Claude.ai 账户）。在官方设置页面确认 | ✅ 完成（已添加到通用设置表 feedbackSurveyRate 之前） |
| 2 | 高 | 缺失设置 | 在沙箱设置表中添加 `filesystem.allowManagedReadPathsOnly` — 仅托管，仅尊重托管 `allowRead` 路径（布尔值，默认 false）。在官方设置页面确认 | ✅ 完成（已添加到沙箱设置表 enableWeakerNetworkIsolation 之前） |
| 3 | 高 | 显示位置 | 将 `showTurnDuration` 和 `terminalProgressBarEnabled` 从显示设置表移至单独的 "Global Config Settings (~/.claude.json)" 子部分。官方文档说明："Adding them to settings.json will trigger a schema validation error" | ✅ 完成（创建了新的含表子部分；从 settings.json 显示设置表和示例中移除） |
| 4 | 高 | 默认值变更 | 修复 `MAX_MCP_OUTPUT_TOKENS` 默认值从 50000 到 25000。官方 /en/env-vars 页面确认默认值：25000 | ✅ 完成（默认值已更新，添加警告阈值说明） |
| 5 | 高 | 缺失环境变量 | 添加 `CLAUDE_CODE_NEW_INIT`、`CLAUDE_CODE_PLUGIN_SEED_DIR`、`DISABLE_FEEDBACK_COMMAND` 到环境变量表。全部在官方 /en/env-vars 页面确认 | ✅ 完成（已添加全部 3 个环境变量到表） |
| 6 | 中 | 验证修复 | 移除 `allow_remote_sessions` 的 "unverified" 注释 — 现已在官方权限页面确认为仅托管设置。上次运行（v2.1.77 #7）错误标记为未验证 | ✅ 完成（已移除 "unverified" 注释） |
| 7 | 中 | 环境变量重命名 | 更新 `DISABLE_BUG_COMMAND` 为 `DISABLE_FEEDBACK_COMMAND` — 官方文档说明 `DISABLE_FEEDBACK_COMMAND` 是当前名称，`DISABLE_BUG_COMMAND` 是"旧名称" | ✅ 完成（已重命名并添加别名说明） |
| 8 | 中 | 描述变更 | 更新 `CLAUDE_CODE_EFFORT_LEVEL` 以包含 `max`（仅 Opus 4.6）和 `auto` 值。官方 /en/env-vars 页面确认："Values: low, medium, high, max (Opus 4.6 only), or auto" | ✅ 完成（描述已更新为所有值和优先级说明） |
| 9 | 中 | 描述变更 | 修复 `CLAUDE_CODE_ENABLE_TASKS` 描述 — 官方："Set to true to enable task tracking in non-interactive mode (-p flag). Tasks are on by default in interactive mode." 报告当前说 "Set to false to disable" | ✅ 完成（描述已更正以匹配官方文档） |
| 10 | 中 | 描述变更 | 更新 `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` 以注明："Equivalent of setting DISABLE_AUTOUPDATER, DISABLE_FEEDBACK_COMMAND, DISABLE_ERROR_REPORTING, and DISABLE_TELEMETRY" | ✅ 完成（描述已更新为等效变量列表） |
| 11 | 中 | 示例更新 | 从快速参考示例中移除 `showTurnDuration` — 根据官方文档不属于 settings.json | ✅ 完成（已从快速参考示例和显示与用户体验示例中移除） |
| 12 | 低 | 环境变量默认值 | 验证 `MCP_TIMEOUT` 默认值（报告说 10000）— 官方文档未指定默认值 | ✅ 完成（已移除未验证的默认值 — 官方文档省略） |

---

## [2026-03-19 12:38 PM PKT] Claude Code v2.1.79

| # | 优先级 | 类型 | 操作 | 状态 |
|---|----------|------|--------|--------|
| 1 | 高 | 缺失环境变量 | 添加 `ANTHROPIC_CUSTOM_MODEL_OPTION`、`ANTHROPIC_CUSTOM_MODEL_OPTION_NAME`、`ANTHROPIC_CUSTOM_MODEL_OPTION_DESCRIPTION` 到通用环境变量表 — 模型配置变量，用于向 `/model` 选择器添加自定义条目。在官方 /en/env-vars 页面确认 | ✅ 完成（已添加 3 个环境变量到表中 ANTHROPIC_BASE_URL 之后） |
| 2 | 高 | 描述变更 | 更新 `CLAUDE_CODE_PLUGIN_SEED_DIR` 从单数到复数："Path to one or more read-only plugin seed directories, separated by `:` on Unix or `;` on Windows"。在 v2.1.79 变更日志中变更。在官方 /en/env-vars 页面确认 | ✅ 完成（描述已更新为多目录支持） |
| 3 | 高 | 沙箱路径前缀 | 修复 sandbox.filesystem 路径前缀文档：`/` = 绝对路径（标准 Unix），`./` = 项目相对路径，`//` = 旧版仍然有效。报告当前显示反转的约定。官方文档明确指出："This syntax differs from Read and Edit permission rules" | ✅ 完成（已更新全部 4 个 sandbox.filesystem 条目的正确前缀约定，添加了跨引用说明到 Read/Edit 权限规则，添加了跨作用域合并详情） |
| 4 | 中 | 描述变更 | 扩展 `CLAUDE_CODE_AUTO_COMPACT_WINDOW` 描述 — 当前 "Auto-compact window behavior configuration" 过于简略。官方文档描述：token 容量、默认值（标准 200K / 扩展 1M）、与 `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE` 的交互、状态行解耦 | ✅ 完成（已扩展描述，包括 token 容量、模型默认值、AUTOCOMPACT_PCT 交互和状态行解耦） |

---

## [2026-03-20 08:41 AM PKT] Claude Code v2.1.80

| # | 优先级 | 类型 | 操作 | 状态 |
|---|----------|------|--------|--------|
| 1 | 高 | 新设置 | 在 MCP 设置表中添加 `channelsEnabled` — 仅托管布尔值，控制 Team 和 Enterprise 用户的频道消息传递。在官方设置页面确认 | ✅ 完成（已添加到 MCP 设置表 allowManagedMcpServersOnly 之后） |
| 2 | 中 | 版本徽章 | 更新报告版本从 v2.1.79 到 v2.1.80 | ✅ 完成（徽章和标题已更新） |

---

## [2026-03-21 09:17 PM PKT] Claude Code v2.1.81

| # | 优先级 | 类型 | 操作 | 状态 |
|---|----------|------|--------|--------|
| 1 | 高 | 缺失设置 (~/.claude.json) | 添加 `autoConnectIde`（布尔值，默认 `false`）和 `autoInstallIdeExtension`（布尔值，默认 `true`）到全局配置设置表。在官方设置页面的 "Global config settings" 下确认 | ✅ 完成（已添加两个键到 ~/.claude.json 表 showTurnDuration 之前） |
| 2 | 高 | 错误设置 | `allow_remote_sessions` 在权限键表中列为仅托管布尔值，但官方权限页面说明："Access to Remote Control and web sessions is not controlled by a managed settings key." 标记为未验证或移除 | ✅ 完成（已重新添加未验证注释，附带官方文档引用和管理 UI 链接） |
| 3 | 中 | 版本升级 | 更新报告版本徽章从 v2.1.80 到 v2.1.81 | ✅ 完成（徽章、标题版本和标题文本已更新） |
| 4 | 中 | 新设置 | 添加 `showClearContextOnPlanAccept` — 在 v2.1.81 变更日志中确认。当 `true` 时，恢复计划接受时的"清除上下文"选项（默认隐藏）。尚不在官方设置页面 — 可能是 `~/.claude.json` 键 | ✅ 完成（已添加到全局配置设置表，附带变更日志来源说明） |
| 5 | 中 | 插件文档 | 在插件设置部分记录 `source: 'settings'` 作为市场来源类型。官方设置页面将其列为 `extraKnownMarketplaces` 的 7 种来源类型之一 | ✅ 完成（已添加全部 7 种来源类型列表，内联市场示例） |
| 6 | 中 | 状态行字段 | 添加 `rate_limits` 字段组到状态行输入字段表 — 包括 `five_hour.used_percentage`、`five_hour.resets_at`、`seven_day.used_percentage`、`seven_day.resets_at`。在 v2.1.80 中添加 | ✅ 完成（已添加 4 个 rate_limits 字段到状态行输入字段表） |

---

## [2026-03-23 10:02 PM PKT] Claude Code v2.1.81

| # | 优先级 | 类型 | 操作 | 状态 |
|---|----------|------|--------|--------|
| 1 | 高 | 缺失设置 (~/.claude.json) | 添加 `editorMode`（字符串，默认 `"normal"`，值：`"normal"` 或 `"vim"`）到全局配置设置表。运行 `/vim` 时自动写入。在官方设置页面确认 | ✅ 完成（已添加到全局配置设置表 autoInstallIdeExtension 之后） |
| 2 | 高 | 文件作用域修复 | 将 `showClearContextOnPlanAccept` 从全局配置设置（~/.claude.json）移至通用设置（settings.json）。官方文档现在将其列在主可用设置表中，而非全局配置表。移除过时注释 "not yet on official settings page" | ✅ 完成（已移至通用设置表 feedbackSurveyRate 之前，移除过时注释） |
| 3 | 中 | 描述变更 | 修复 `terminalProgressBarEnabled` 支持的终端从 "Windows Terminal, iTerm2" 到 "ConEmu, Ghostty 1.2.0+, and iTerm2 3.6.6+"，根据官方文档 | ✅ 完成（终端列表已更新） |
| 4 | 中 | 描述变更 | 添加 "Config tool" 到 `availableModels` 描述 — 官方文档说明 "via `/model`, `--model`, Config tool, or `ANTHROPIC_MODEL`"。报告当前省略 "Config tool" | ✅ 完成（已添加 "Config tool" 到描述） |

---

## [2026-03-25 08:16 PM PKT] Claude Code v2.1.83

| # | 优先级 | 类型 | 操作 | 状态 |
|---|----------|------|--------|--------|
| 1 | 高 | 新设置 | 在权限部分添加 `autoMode` — 对象，包含 `environment`、`allow`、`soft_deny` 数组用于配置自动模式分类器。不从共享项目设置（`.claude/settings.json`）读取。可在用户、本地和托管设置中使用。在官方设置 + 权限页面确认 | ✅ 完成（已添加到权限键表，含完整描述、作用域限制和 `claude auto-mode defaults` 说明） |
| 2 | 高 | 新设置 | 在权限部分添加 `disableAutoMode` — 字符串，设为 `"disable"` 以阻止自动模式激活。从 Shift+Tab 循环中移除 `auto`。可在任何设置级别设置，在托管设置中最有用。在官方设置 + 权限页面确认 | ✅ 完成（已添加到权限键表 `autoMode` 之后） |
| 3 | 高 | 新权限模式 | 在权限模式表中添加 `auto` — 后台分类器替换手动提示。研究预览。需要 Team 计划 + Sonnet/Opus 4.6。在官方 permission-modes 页面确认 | ✅ 完成（已添加到权限模式表，含分类器详情和回退行为） |
| 4 | 高 | 新设置 | 在沙箱设置表中添加 `sandbox.failIfUnavailable` — 布尔值，默认 `false`，当沙箱启用但无法启动时以错误退出而非在非沙箱环境运行。在 v2.1.83 变更日志中确认 | ✅ 完成（已添加到沙箱设置表 `sandbox.enabled` 之后） |
| 5 | 高 | 新设置 | 在通用设置表中添加 `disableDeepLinkRegistration` — 布尔值，阻止 `claude-cli://` 协议处理程序注册。在 v2.1.83 变更日志中确认 | ✅ 完成（已添加到通用设置表 `feedbackSurveyRate` 之前） |
| 6 | 高 | 缺失环境变量 | 添加 `CLAUDE_CODE_SUBPROCESS_ENV_SCRUB` 到通用环境变量表 — 设为 `1` 以从子进程环境（Bash 工具、钩子、MCP stdio 服务器）中清除 Anthropic 和云提供商凭证。在 v2.1.83 变更日志中确认 | ✅ 完成（已添加到环境变量表 `CLAUDE_CODE_SUBAGENT_MODEL` 之后） |
| 7 | 高 | 设置层级 | 在托管设置部分添加 `managed-settings.d/` 放置目录 — 独立策略片段与 `managed-settings.json` 并存，按字母顺序合并。在 v2.1.83 变更日志中确认 | ✅ 完成（已添加为托管设置交付方式下的项目符号） |
| 8 | 高 | 损坏链接 | 修复来源中的 `https://claudelog.com/configuration/` — 返回 403 Forbidden。移除或替换为可用源 | ✅ 完成（已替换为 `https://claudelog.com/claude-code-changelog/`，已验证可用） |
| 9 | 中 | 版本徽章 | 更新报告版本从 v2.1.81 到 v2.1.83 | ✅ 完成（徽章和标题已在阶段 2.6 更新） |
| 10 | 中 | 示例更新 | 添加 `autoMode` 到快速参考示例以演示自动模式分类器配置 | ✅ 完成（已在 `permissions` 块之前添加含 `environment` 数组的 `autoMode` 块） |
| 11 | 中 | 路径变更 | 修复 Windows 注册表路径从 `Software\\Anthropic\\ClaudeCode` 到 `SOFTWARE\\Policies\\ClaudeCode`（HKLM 和 HKCU）。官方文档已更新使用 `Policies` 子键 | ✅ 完成（已更新为 `HKLM\\SOFTWARE\\Policies\\ClaudeCode` 和 `HKCU\\SOFTWARE\\Policies\\ClaudeCode`，附带优先级说明） |
| 12 | 低 | 缺失别名 | 添加 `opus[1m]` 到模型别名表 — 带 1M 上下文的 Opus 4.6，从 v2.1.75 起 Max/Team/Enterprise 默认可用 | ✅ 完成（已添加到模型别名表 `sonnet[1m]` 之后） |
