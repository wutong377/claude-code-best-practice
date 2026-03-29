# 命令报告 — 变更日志历史

## 状态说明

| 状态 | 含义 |
|------|------|
| ✅ `COMPLETE (reason)` | 操作已执行并成功解决 |
| ❌ `INVALID (reason)` | 发现不正确、不适用或有意为之 |
| ✋ `ON HOLD (reason)` | 操作延期 — 等待外部依赖或用户决定 |

---

## [2026-03-13 04:23 PM PKT] Claude Code v2.1.74

| # | 优先级 | 类型 | 操作 | 状态 |
|---|--------|------|------|------|
| 1 | 高 | 新字段 | 在 frontmatter 表格中添加 `name` — 技能的显示名称 | ❌ INVALID (技能专用字段，不适用于命令 frontmatter) |
| 2 | 高 | 新字段 | 在 frontmatter 表格中添加 `disable-model-invocation` — 防止自动加载 | ❌ INVALID (技能专用字段，不适用于命令 frontmatter) |
| 3 | 高 | 新字段 | 在 frontmatter 表格中添加 `user-invocable` — 从 `/` 菜单中隐藏 | ❌ INVALID (技能专用字段，不适用于命令 frontmatter) |
| 4 | 高 | 新字段 | 在 frontmatter 表格中添加 `context` — fork 以在子代理上下文中运行 | ❌ INVALID (技能专用字段，不适用于命令 frontmatter) |
| 5 | 高 | 新字段 | 在 frontmatter 表格中添加 `agent` — context: fork 的子代理类型 | ❌ INVALID (技能专用字段，不适用于命令 frontmatter) |
| 6 | 高 | 新字段 | 在 frontmatter 表格中添加 `hooks` — 作用于技能的生命周期钩子 | ❌ INVALID (技能专用字段，不适用于命令 frontmatter) |
| 7 | 高 | 新命令 | 添加 `/btw <question>` — 提出快速附带问题，不添加到对话中 | ✅ COMPLETE (在 Session 标签下添加为 #53) |
| 8 | 高 | 新命令 | 添加 `/hooks` — 管理工具事件的钩子配置 | ✅ COMPLETE (在 Extensions 标签下添加为 #30) |
| 9 | 高 | 新命令 | 添加 `/insights` — 生成会话分析报告 | ✅ COMPLETE (在 Context 标签下添加为 #17) |
| 10 | 高 | 新命令 | 添加 `/plugin` — 管理 Claude Code 插件 | ✅ COMPLETE (在 Extensions 标签下添加为 #33) |
| 11 | 高 | 新命令 | 添加 `/skills` — 列出可用的技能 | ✅ COMPLETE (在 Extensions 标签下添加为 #35) |
| 12 | 高 | 新命令 | 添加 `/upgrade` — 打开升级页面以切换计划层级 | ✅ COMPLETE (在 Auth 标签下添加为 #3) |
| 13 | 高 | 移除命令 | 移除 `/output-style` — 在 v2.1.73 中已弃用，请使用 `/config` 代替 | ✅ COMPLETE (从 Config 标签中移除) |
| 14 | 高 | 移除命令 | 移除 `/bug` 行 — 现在作为别名列在 `/feedback` 下 | ✅ COMPLETE (移除该行，在 /feedback 描述中添加 "Alias: /bug") |
| 15 | 高 | 更改描述 | 更新 `/passes` — 从评审通行证改为推荐分享 | ✅ COMPLETE (更新描述，保留在 Model 标签中) |
| 16 | 高 | 更改描述 | 更新 `/review` — 已弃用，被 `code-review` 市场插件取代 | ✅ COMPLETE (更新 Project 标签中的描述) |
| 17 | 中 | 更改描述 | 更新 `/stickers` — 从 UI 贴纸包改为订购实体贴纸 | ✅ COMPLETE (更新 Config 标签中的描述) |

---

## [2026-03-15 12:50 PM PKT] Claude Code v2.1.76

| # | 优先级 | 类型 | 操作 | 状态 |
|---|--------|------|------|------|
| 1 | 高 | 新命令 | 在 Config 标签中添加 `/color [color\|default]` — 设置当前会话的提示栏颜色 | ✅ COMPLETE (在 Config 标签下添加为 #4) |
| 2 | 高 | 新命令 | 在 Model 标签中添加 `/effort [low\|medium\|high\|max\|auto]` — 设置模型努力级别 | ✅ COMPLETE (在 Model 标签下添加为 #38) |
| 3 | 中 | 更改描述 | 更新 `/status` — 现为"打开设置界面（状态标签页）"，而非"显示简洁的会话状态摘要" | ✅ COMPLETE (更新 Context 标签中 #20 的描述) |
| 4 | 中 | 更改描述 | 更新 `/desktop` — 现为"在 Claude Code Desktop 应用中继续当前会话。仅限 macOS 和 Windows。" | ✅ COMPLETE (更新 Remote 标签中 #49 的描述) |
| 5 | 低 | 更改参数 | 更新 `/init` — 官方文档移除了 `[prompt]` 参数提示 | ✅ COMPLETE (移除 Project 标签中 #45 的 [prompt] 提示) |

---

## [2026-03-17 12:45 PM PKT] Claude Code v2.1.77

| # | 优先级 | 类型 | 操作 | 状态 |
|---|--------|------|------|------|
| 1 | 高 | 新别名 | 在 `/fork` 条目中添加 `Alias: /branch`（v2.1.77 将 fork 重命名为 branch） | ✅ COMPLETE (在 Session 标签中的 /fork 处添加 "Alias: /branch"，位于 #59) |
| 2 | 高 | 新别名 | 为 8 个命令添加别名：`/clear` (+/reset, /new)、`/config` (+/settings)、`/desktop` (+/app)、`/exit` (+/quit)、`/rewind` (+/checkpoint)、`/resume` (+/continue)、`/remote-control` (+/rc)、`/mobile` (+/ios, /android) | ✅ COMPLETE (为所有 8 个命令描述添加别名标注) |
| 3 | 中 | 更改描述 | 更新 `/diff` — "打开交互式差异查看器，显示未提交的更改和每轮对话的差异" | ✅ COMPLETE (更新 Project 标签中 #44 的描述) |
| 4 | 中 | 更改描述 | 更新 `/memory` — "编辑 CLAUDE.md 记忆文件，启用或禁用自动记忆，并查看自动记忆条目" | ✅ COMPLETE (更新 Memory 标签中 #37 的描述) |
| 5 | 中 | 更改描述 | 更新 `/copy` — "将最后一条助手回复复制到剪贴板。显示代码块的交互式选择器" | ✅ COMPLETE (更新 Export 标签中 #27 的描述) |
| 6 | 中 | 更改描述 | 更新 `/mobile` — "显示二维码以下载 Claude 移动应用" | ✅ COMPLETE (更新 Remote 标签中 #52 的描述和别名) |
| 7 | 中 | 更改描述 | 更新 `/remote-control` — "使此会话可从 claude.ai 进行远程控制" | ✅ COMPLETE (更新 Remote 标签中 #53 的描述和别名) |
| 8 | 低 | Frontmatter 范围 | 6 个技能专用字段仍不在报告中（有意限定范围） | ❌ INVALID (技能专用字段 — 与 v2.1.74 运行时判断相同) |

---

## [2026-03-18 11:38 PM PKT] Claude Code v2.1.78

| # | 优先级 | 类型 | 操作 | 状态 |
|---|--------|------|------|------|
| 1 | 高 | 新命令 | 在 Config 标签中添加 `/voice` — 切换按键说话的语音听写 | ✅ COMPLETE (在 Config 标签下添加为 #15) |
| 2 | 高 | 反转别名 | 将 `/fork` → `/branch` 交换为主命令，`/fork` 作为别名 | ✅ COMPLETE (在 Session 标签中交换为 `/branch`，位于 #56，按字母顺序重新排序) |
| 3 | 中 | 新别名 | 为 `/permissions` 添加 `/allowed-tools` 别名 | ✅ COMPLETE (在 Config 标签中为 #7 添加别名) |
| 4 | 中 | 新参数 | 为 `/copy` 添加 `[N]` 参数语法 | ✅ COMPLETE (在 Export 标签中更新为 `/copy [N]`，位于 #28) |
| 5 | 低 | Frontmatter 范围 | 6 个技能专用字段不在报告中（有意限定范围） | ❌ INVALID (技能专用字段 — 与 v2.1.74 和 v2.1.77 运行时判断相同) |

---

## [2026-03-19 11:54 AM PKT] Claude Code v2.1.79

| # | 优先级 | 类型 | 操作 | 状态 |
|---|--------|------|------|------|
| 1 | 低 | Frontmatter 范围 | 6 个技能专用字段不在报告中（有意限定范围） | ❌ INVALID (技能专用字段 — 与 v2.1.74、v2.1.77 和 v2.1.78 运行时判断相同) |

---

## [2026-03-20 08:33 AM PKT] Claude Code v2.1.80

| # | 优先级 | 类型 | 操作 | 状态 |
|---|--------|------|------|------|
| 1 | 中 | 新字段 | 在 frontmatter 表格中添加 `effort` — 调用命令时覆盖模型努力级别（v2.1.80） | ✅ COMPLETE (添加为第 5 个字段，然后在添加完整字段集时重新定位为第 8 个) |
| 2 | 高 | QA 修正 | 添加 6 个缺失的字段（`name`、`disable-model-invocation`、`user-invocable`、`context`、`agent`、`hooks`）— 官方文档声明命令支持与技能"相同的 frontmatter"；之前的 INVALID 判断（v2.1.74–v2.1.79）不正确 | ✅ COMPLETE (添加所有 6 个字段，计数从 5 更新为 11，字段顺序与官方文档一致) |
| 3 | 高 | 跨报告修复 | 在技能报告（`claude-skills.md`）中添加 `effort` — 该字段在那里也缺失 | ✅ COMPLETE (在技能报告中添加为第 8 个字段，计数从 10 更新为 11) |

---

## [2026-03-21 09:08 PM PKT] Claude Code v2.1.81

无优先操作项 — 报告与官方文档完全同步（11 个 frontmatter 字段，63 个内置命令）。

---

## [2026-03-23 09:48 PM PKT] Claude Code v2.1.81

无优先操作项 — 报告与官方文档完全同步（11 个 frontmatter 字段，63 个内置命令）。

---

## [2026-03-25 08:07 PM PKT] Claude Code v2.1.83

| # | 优先级 | 类型 | 操作 | 状态 |
|---|--------|------|------|------|
| 1 | 高 | 新命令 | 在 Remote 标签中添加 `/schedule [description]` — 创建、更新、列出或运行 Cloud 定时任务 | ✅ COMPLETE (在 Remote 标签下添加为 #56，计数从 63 更新为 64) |
