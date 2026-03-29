# 变更日志 — README CONCEPTS 章节

追踪 README CONCEPTS 表格与官方 Claude Code 文档之间的偏差。

## 状态说明

| 状态 | 含义 |
|------|------|
| ✅ `COMPLETE (原因)` | 已采取行动并成功解决 |
| ❌ `INVALID (原因)` | 发现的问题不正确、不适用或属于预期行为 |
| ✋ `ON HOLD (原因)` | 行动已推迟 — 等待外部依赖或用户决策 |

---

## [2026-03-02 11:14 AM PKT] Claude Code v2.1.63

| # | 优先级 | 类型 | 行动 | 状态 |
|---|--------|------|------|------|
| 1 | 高 | 损坏的 URL | 将权限 URL 从 `/iam` 修复为 `/permissions` | ✅ 已完成 (URL 已更新为 /permissions) |
| 2 | 高 | 缺失概念 | 在 CONCEPTS 表格中添加 Agent Teams 行 | ✅ 已完成 (已添加行，位置为 ~\/\.claude\/teams\/) |
| 3 | 高 | 缺失概念 | 在 CONCEPTS 表格中添加 Keybindings 行 | ✅ 已完成 (已添加行，位置为 ~\/\.claude\/keybindings\.json) |
| 4 | 高 | 缺失概念 | 在 CONCEPTS 表格中添加 Model Configuration 行 | ✅ 已完成 (已添加行，位置为 \.claude\/settings\.json) |
| 5 | 高 | 缺失概念 | 在 CONCEPTS 表格中添加 Auto Memory 行 | ✅ 已完成 (已添加行，位置为 ~\/\.claude\/projects\/<project>\/memory\/) |
| 6 | 高 | 过时锚点 | 将 Rules URL 锚点从 `#modular-rules-with-clauderules` 修复为 `#organize-rules-with-clauderules` | ✅ 已完成 (锚点已更新) |
| 7 | 中 | 缺失概念 | 在 CONCEPTS 表格中添加 Checkpointing 行 | ✅ 已完成 (已添加行，位置为自动基于 git) |
| 8 | 中 | 缺失概念 | 在 CONCEPTS 表格中添加 Status Line 行 | ✅ 已完成 (已添加行，位置为 ~\/\.claude\/settings\.json) |
| 9 | 中 | 缺失概念 | 在 CONCEPTS 表格中添加 Remote Control 行 | ✅ 已完成 (已添加行，位置为 CLI \/ claude\.ai) |
| 10 | 中 | 缺失概念 | 在 CONCEPTS 表格中添加 Fast Mode 行 | ✅ 已完成 (已添加行，位置为 \.claude\/settings\.json) |
| 11 | 中 | 缺失概念 | 在 CONCEPTS 表格中添加 Headless Mode 行 | ✅ 已完成 (已添加行，位置为 CLI 标志 -p) |
| 12 | 低 | 描述变更 | 更新 Memory 描述以提及 auto memory | ✅ 已完成 (描述和位置已更新) |
| 13 | 低 | 位置变更 | 更新 MCP Servers 位置以包含 `.mcp.json` | ✅ 已完成 (位置已更新以包含 .mcp.json) |
| 14 | 低 | 缺失徽章 | 为 Hooks 行添加 Implemented 徽章 | ✅ 已完成 (已添加 Implemented 徽章，链接到 .claude/hooks/) |

---

## [2026-03-02 11:57 AM PKT] Claude Code v2.1.63

| # | 优先级 | 类型 | 行动 | 状态 |
|---|--------|------|------|------|
| 1 | 高 | 表格整合 | 将 CONCEPTS 表格从 22 行整合为 10 行 — 将相关概念折叠为内联文档链接 | ✅ 已完成 (22 → 10 行) |
| 2 | 中 | 合并概念 | 将 Marketplaces 折叠到 Plugins 行作为内联链接 | ✅ 已完成 (链接到 /discover-plugins) |
| 3 | 中 | 合并概念 | 将 Agent Teams 折叠到 Sub-Agents 行作为内联链接 | ✅ 已完成 (链接到 /agent-teams) |
| 4 | 中 | 合并概念 | 将 Permissions、Model Config、Output Styles、Sandboxing、Keybindings、Status Line、Fast Mode 折叠到 Settings 行作为内联链接 | ✅ 已完成 (7 个概念已折叠并附带文档链接) |
| 5 | 中 | 合并概念 | 将 Auto Memory 和 Rules 折叠到 Memory 行作为内联链接 | ✅ 已完成 (链接到 /memory 和 /memory#organize-rules-with-clauderules) |
| 6 | 中 | 合并概念 | 将 Headless Mode 折叠到 Remote Control 行作为内联链接 | ✅ 已完成 (链接到 /headless) |
| 7 | 低 | 重新排序 | 按逻辑分组重新排序表格：构建块 → 扩展 → 配置 → 上下文 → 运行时 | ✅ 已完成 (按关注点分组，而非时间顺序) |

---

## [2026-03-07 08:40 AM PKT] Claude Code v2.1.71

| # | 优先级 | 类型 | 行动 | 状态 |
|---|--------|------|------|------|
| 1 | 高 | 损坏的 URL | 在 TIPS 中修复 `context-management` → `interactive-mode`（第 112、115、135 行） | ✅ 已完成 (3 处已替换为 interactive-mode) |
| 2 | 高 | 损坏的 URL | 在 TIPS 中修复 `model-configuration` → `model-config`（第 115、116、135 行） | ✅ 已完成 (3 处已替换为 model-config) |
| 3 | 高 | 损坏的 URL | 在 TIPS 中修复 `usage-billing` → `costs`（第 115 行） | ✅ 已完成 (已替换为 costs) |
| 4 | 高 | 损坏的 URL | 移除 STARTUPS 中的 `cowork` URL（第 167 行）— 页面不存在 | ✅ 已完成 (超链接已移除，保留纯文本) |
| 5 | 高 | 缺失概念 | 在 CONCEPTS 和 Hot 区域添加 Scheduled Tasks 行（`/loop`、cron 工具） | ✅ 已完成 (由用户添加到两个表格 + /loop 提示 + Boris 推文) |
| 6 | 中 | 位置变更 | 将 Agent Teams 位置从 `.claude/agents/<name>.md` 更新为 `built-in (env var)` | ✅ 已完成 (位置已更新为内置环境变量) |

---

## [2026-03-10 01:18 PM PKT] Claude Code v2.1.72

| # | 优先级 | 类型 | 行动 | 状态 |
|---|--------|------|------|------|
| 1 | 高 | 损坏的 URL | 在 CONCEPTS 表格（第 24 行）中将 Commands URL 从 `/slash-commands` 修复为 `/skills` — `/slash-commands` 提供 Skills 页面内容；文档称"commands 已合并到 skills" | ❌ 无效 (URL 仍可解析；用户选择保持原样) |
| 2 | 高 | 损坏的 URL | 在 TIPS 区域（第 108 行）中将 Commands URL 从 `/slash-commands` 修复为 `/skills` — 同样的过时 URL | ❌ 无效 (URL 仍可解析；用户选择保持原样) |
| 3 | 中 | 缺失内联链接 | 将 Interactive Mode（`/interactive-mode`）作为内联链接添加到 CLI Startup Flags 行 — 涵盖 /compact、/clear、/context、/extra-usage | ✅ 已完成 (内联链接已添加到 CLI Startup Flags 描述) |
| 4 | 中 | 缺失内联链接 | 将 Costs（`/costs`）作为内联链接添加到 Settings 行 — 涵盖 /usage、billing、pay-as-you-go | ❌ 无效 (用户选择跳过) |
| 5 | 低 | 缺失概念 | 考虑添加 IDE Integrations 行（VS Code、JetBrains、Desktop App、Web）或 Best Practices 的内联链接 | ❌ 无效 (用户选择跳过 — 平台入口，而非配置概念) |
| 6 | 高 | 缺失概念 | 在 Hot 表格中添加 Code Review 行 — 多智能体 PR 分析（研究预览版，Teams & Enterprise） | ✅ 已完成 (作为第一个 Hot 条目添加行，附带博客链接和最佳实践推文) |
| 7 | 中 | 新徽章 | 创建 `!/tags/beta.svg` 标签（黄色，38x20px）并添加到 Hot 表格中的 Code Review 和 Agent Teams | ✅ 已完成 (beta.svg 已创建；已添加到 Code Review 和 Agent Teams 行) |
| 8 | 中 | 重新排序 | 按发布日期排序 Hot 表格（最新在前）：Code Review → Scheduled Tasks → Voice Mode → Agent Teams → Remote Control → Git Worktrees → Ralph Wiggum | ✅ 已完成 (Voice Mode 和 Agent Teams 已交换以匹配时间顺序) |

---

## [2026-03-12 12:22 PM PKT] Claude Code v2.1.74

| # | 优先级 | 类型 | 行动 | 状态 |
|---|--------|------|------|------|
| 1 | 高 | 损坏的 URL | 在 CONCEPTS 表格（第 24 行）中将 Commands URL 从 `/slash-commands` 修复为 `/skills` — `/slash-commands` 重定向到 `/skills` 页面 | ❌ 无效 (2026-03-10 以来重复出现；URL 仍可解析；用户选择保持原样) |
| 2 | 低 | 验证 | 所有外部文档 URL 已验证 — 未发现损坏链接 | ✅ 已完成 (所有 20+ URL 返回有效页面) |
| 3 | 低 | 验证 | 所有本地徽章文件路径已验证 — 无缺失文件 | ✅ 已完成 (所有徽章目标在文件系统中存在) |
| 4 | 低 | 验证 | Memory 锚点 `#organize-rules-with-clauderules` 已在目标页面上验证 | ✅ 已完成 (/memory 页面存在该标题) |
| 5 | 低 | 验证 | 所有 CONCEPTS 描述已与官方文档核对 | ✅ 已完成 (未检测到描述偏差) |

---

## [2026-03-15 12:48 PM PKT] Claude Code v2.1.76

| # | 优先级 | 类型 | 行动 | 状态 |
|---|--------|------|------|------|
| 1 | 高 | 过时 URL | Commands URL `/slash-commands` 提供 Skills 页面 — 文档称"commands 已合并到 skills" | ❌ 无效 (2026-03-10 以来重复出现；URL 仍可解析；用户选择保持原样) |
| 2 | 中 | 缺失徽章 | Remote Control (Hot) 没有徽章 — 唯一没有任何 BP 或 Impl 徽章的 Hot 项目 | ✅ 已完成 (已添加 BP 徽章链接到官方文档页面) |
| 3 | 低 | 命名 | README 中的"Sub-Agents"与官方文档中的"subagents"（一个词）— 外观不一致 | ✅ 已完成 (在 CONCEPTS 表格中重命名为"Subagents") |
| 4 | 低 | 验证 | 所有 27 个外部文档 URL 已验证 — 未发现损坏链接 | ✅ 已完成 (所有 URL 返回有效页面) |
| 5 | 低 | 验证 | 所有本地徽章文件路径已验证 — 无缺失文件 | ✅ 已完成 (所有徽章目标在文件系统中存在) |
| 6 | 低 | 验证 | Memory 锚点 `#organize-rules-with-clauderules` 已在 /memory 页面上确认 | ✅ 已完成 (章节标题存在) |
| 7 | 低 | 验证 | 所有 CONCEPTS 描述已与官方文档核对 — 未检测到偏差 | ✅ 已完成 (所有 13 个 CONCEPTS + 9 个 Hot 行描述准确) |

---

## [2026-03-17 12:46 PM PKT] Claude Code v2.1.77

| # | 优先级 | 类型 | 行动 | 状态 |
|---|--------|------|------|------|
| 1 | 高 | 过时 URL | Commands URL `/slash-commands` 提供 Skills 页面 — 文档称"commands 已合并到 skills" | ❌ 无效 (2026-03-10 以来重复出现；URL 仍可解析；用户选择保持原样) |
| 2 | 高 | 描述变更 | Hooks 描述称"确定性脚本"，但 hooks 现在包含 4 种类型：command、HTTP、prompt 和 agent — 只有 command hooks 是确定性的 | ✅ 已完成 (在 CONCEPTS 表格中更新为"用户定义的处理程序（脚本、HTTP、提示词、智能体）") |
| 3 | 中 | 缺失概念 | Desktop App 有专门的文档页面 `/desktop` — 不在 CONCEPTS 或 Hot 表格中 | ❌ 无效 (用户选择跳过 — Desktop 是平台入口，而非配置概念) |
| 4 | 中 | URL 变更 | Hooks 文档现在分为指南（`/hooks-guide`）和参考（`/hooks`）— CONCEPTS 只链接到参考 | ✅ 已完成 (指南链接已作为内联链接添加到 Hooks 行描述) |
| 5 | 低 | 验证 | 所有 28 个外部文档 URL 已验证 — 未发现损坏链接 | ✅ 已完成 (所有 URL 返回有效页面，包括 /slash-commands 重定向) |
| 6 | 低 | 验证 | 所有本地徽章文件路径已验证 — 无缺失文件 | ✅ 已完成 (所有 20 个徽章目标在文件系统中存在) |
| 7 | 低 | 验证 | Memory 锚点 `#organize-rules-with-clauderules` 已在 /memory 页面上确认 | ✅ 已完成 (章节标题存在) |
| 8 | 低 | 验证 | 所有 CONCEPTS 描述已与官方文档核对 | ✅ 已完成 (检测到 Hooks 描述偏差 — 见 #2) |

---

## [2026-03-18 11:43 PM PKT] Claude Code v2.1.78

| # | 优先级 | 类型 | 行动 | 状态 |
|---|--------|------|------|------|
| 1 | 高 | 过时 URL | Commands URL `/slash-commands` 提供 Skills 页面 — 文档称"commands 已合并到 skills" | ❌ 无效 (2026-03-10 以来重复出现；URL 仍可解析；用户选择保持原样) |
| 2 | 高 | URL+名称变更 | Hot 表格中的 Voice Mode 链接到推文而非官方文档 `/voice-dictation`；官方名称是"Voice Dictation" | ✅ 已完成 (重命名为"Voice Dictation"，链接到 /voice-dictation，描述已更新；BP 徽章保留链接到推文；同时更新了 STARTUPS 表格) |
| 3 | 低 | 验证 | 所有 29 个外部文档 URL 已验证 — 未发现损坏链接 | ✅ 已完成 (所有 URL 返回有效页面，包括 /slash-commands 重定向) |
| 4 | 低 | 验证 | 所有本地徽章文件路径已验证 — 无缺失文件 | ✅ 已完成 (所有 20+ 徽章目标在文件系统中存在) |
| 5 | 低 | 验证 | Memory 锚点 `#organize-rules-with-clauderules` 已在 /memory 页面上确认 | ✅ 已完成 (章节标题存在) |
| 6 | 低 | 验证 | 所有 CONCEPTS 描述已与官方文档核对 — 未检测到偏差 | ✅ 已完成 (所有描述准确) |

---

## [2026-03-19 11:59 AM PKT] Claude Code v2.1.79

| # | 优先级 | 类型 | 行动 | 状态 |
|---|--------|------|------|------|
| 1 | 高 | 过时 URL | Commands URL `/slash-commands` 提供 Skills 页面 — 文档称"commands 已合并到 skills" | ❌ 无效 (2026-03-10 以来重复出现；URL 仍可解析；用户选择保持原样) |
| 2 | 低 | 验证 | 所有 30 个外部文档 URL 已验证 — 未发现损坏链接 | ✅ 已完成 (所有 URL 返回有效页面，包括 /slash-commands 重定向) |
| 3 | 低 | 验证 | 所有本地徽章文件路径已验证 — 无缺失文件 | ✅ 已完成 (所有 20+ 徽章目标在文件系统中存在) |
| 4 | 低 | 验证 | Memory 锚点 `#organize-rules-with-clauderules` 已在 /memory 页面上确认 | ✅ 已完成 (章节标题存在) |
| 5 | 低 | 验证 | 所有 CONCEPTS 描述已与官方文档核对 — 未检测到偏差 | ✅ 已完成 (所有描述准确) |

---

## [2026-03-20 08:38 AM PKT] Claude Code v2.1.80

| # | 优先级 | 类型 | 行动 | 状态 |
|---|--------|------|------|------|
| 1 | 高 | 缺失概念 | 在 Hot 表格中添加 Channels 行 — 从 Telegram/Discord/webhooks 推送事件到运行中的会话（研究预览版，v2.1.80） | ✅ 已完成 (作为第一个 Hot 条目添加行，附带 beta 徽章和 Reference 链接) |
| 2 | 高 | 过时 URL | Commands URL `/slash-commands` 提供 Skills 页面 — 文档称"commands 已合并到 skills" | ❌ 无效 (2026-03-10 以来重复出现；URL 仍可解析；用户选择保持原样) |
| 3 | 中 | 缺失深度链接 | Git Worktrees URL 应添加锚点 `#run-parallel-claude-code-sessions-with-git-worktrees` | ✅ 已完成 (锚点已添加到 Hot 表格中的 Git Worktrees URL) |
| 4 | 低 | 缺失内联链接 | Plugins 行可以添加 `[Marketplaces](https://code.claude.com/docs/en/plugin-marketplaces)` 子链接 | ✅ 已完成 (已将 Marketplaces 内联链接添加到 Plugins 行) |
| 5 | 低 | 验证 | 所有 31 个外部文档 URL 已验证 — 未发现损坏链接 | ✅ 已完成 (所有 URL 返回有效页面，包括 /slash-commands 重定向) |
| 6 | 低 | 验证 | 所有本地徽章文件路径已验证 — 无缺失文件 | ✅ 已完成 (所有 20+ 徽章目标在文件系统中存在) |
| 7 | 低 | 验证 | Memory 锚点 `#organize-rules-with-clauderules` 已在 /memory 页面上确认 | ✅ 已完成 (章节标题存在) |
| 8 | 低 | 验证 | 所有 CONCEPTS 描述已与官方文档核对 — 未检测到偏差 | ✅ 已完成 (所有描述准确) |

---

## [2026-03-21 09:12 PM PKT] Claude Code v2.1.81

| # | 优先级 | 类型 | 行动 | 状态 |
|---|--------|------|------|------|
| 1 | 高 | 过时 URL | Commands URL `/slash-commands` 提供 Skills 页面 — 文档称"commands 已合并到 skills" | ❌ 无效 (2026-03-10 以来重复出现；URL 仍可解析；用户选择保持原样) |
| 2 | 低 | 验证 | 所有 32 个外部文档 URL 已验证 — 未发现损坏链接 | ✅ 已完成 (所有 URL 返回有效页面，包括 /slash-commands 重定向) |
| 3 | 低 | 验证 | 所有本地徽章文件路径已验证 — 无缺失文件 | ✅ 已完成 (所有 20+ 徽章目标在文件系统中存在) |
| 4 | 低 | 验证 | Memory 锚点 `#organize-rules-with-clauderules` 已在 /memory 页面上确认 | ✅ 已完成 (章节标题存在) |
| 5 | 低 | 验证 | Git Worktrees 锚点 `#run-parallel-claude-code-sessions-with-git-worktrees` 已在 /common-workflows 页面上确认 | ✅ 已完成 (章节标题存在) |
| 6 | 低 | 验证 | 所有 CONCEPTS 描述已与官方文档核对 — 未检测到偏差 | ✅ 已完成 (所有描述准确) |

---

## [2026-03-23 09:53 PM PKT] Claude Code v2.1.81

| # | 优先级 | 类型 | 行动 | 状态 |
|---|--------|------|------|------|
| 1 | 高 | 过时 URL | Commands URL `/slash-commands` 提供 Skills 页面 — 文档称"commands 已合并到 skills" | ❌ 无效 (2026-03-10 以来重复出现；URL 仍可解析；用户选择保持原样) |
| 2 | 低 | 验证 | 所有 33 个外部文档 URL 已验证 — 未发现损坏链接 | ✅ 已完成 (所有 URL 返回有效页面，包括 /slash-commands 重定向) |
| 3 | 低 | 验证 | 所有本地徽章文件路径已验证 — 无缺失文件 | ✅ 已完成 (所有 20+ 徽章目标在文件系统中存在) |
| 4 | 低 | 验证 | Memory 锚点 `#organize-rules-with-clauderules` 已在 /memory 页面上确认 | ✅ 已完成 (章节标题存在) |
| 5 | 低 | 验证 | Git Worktrees 锚点 `#run-parallel-claude-code-sessions-with-git-worktrees` 已在 /common-workflows 页面上确认 | ✅ 已完成 (章节标题存在) |
| 6 | 低 | 验证 | 所有 CONCEPTS 描述已与官方文档核对 — 未检测到偏差 | ✅ 已完成 (所有描述准确) |

---

## [2026-03-25 08:12 PM PKT] Claude Code v2.1.83

| # | 优先级 | 类型 | 行动 | 状态 |
|---|--------|------|------|------|
| 1 | 高 | 过时 URL | Commands URL `/slash-commands` 提供 Skills 页面 — 文档称"commands 已合并到 skills" | ❌ 无效 (2026-03-10 以来重复出现；URL 仍可解析；用户选择保持原样) |
| 2 | 中 | URL 变更 | Simplify & Batch 主链接指向推文而非官方文档 `/skills#bundled-skills` — 现在是官方捆绑技能 | ✅ 已完成 (主链接已更新为 /skills#bundled-skills；BP 徽章保留链接到 Boris 的推文) |
| 3 | 低 | 验证 | 所有 34 个外部文档 URL 已验证 — 未发现损坏链接 | ✅ 已完成 (所有 URL 返回有效页面，包括 /slash-commands 重定向) |
| 4 | 低 | 验证 | 所有本地徽章文件路径已验证 — 无缺失文件 | ✅ 已完成 (所有 20+ 徽章目标在文件系统中存在) |
| 5 | 低 | 验证 | Memory 锚点 `#organize-rules-with-clauderules` 已在 /memory 页面上确认 | ✅ 已完成 (章节标题存在) |
| 6 | 低 | 验证 | Git Worktrees 锚点 `#run-parallel-claude-code-sessions-with-git-worktrees` 已在 /common-workflows 页面上确认 | ✅ 已完成 (章节标题存在) |
| 7 | 低 | 验证 | 所有 CONCEPTS 描述已与官方文档核对 — 未检测到偏差 | ✅ 已完成 (所有描述准确) |
| 8 | 高 | 缺失概念 | 在 Hot 表格中添加 Auto Mode 行 — 后台安全分类器取代权限提示（研究预览版，Team/Enterprise） | ✅ 已完成 (作为第一个 Hot 条目添加行，附带 beta 徽章、链接到 @claudeai 推文的 BP 徽章和博客链接) |
