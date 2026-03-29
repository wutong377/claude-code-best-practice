# 命令最佳实践

![最后更新](https://img.shields.io/badge/Last_Updated-Mar%2025%2C%202026%208%3A07%20PM%20PKT-white?style=flat&labelColor=555)<br>
[![已实现](https://img.shields.io/badge/Implemented-2ea44f?style=flat)](../implementation/claude-commands-implementation.md)

Claude Code 命令 —— frontmatter 字段和官方内置斜杠命令。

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
| `name` | string | 否 | 显示名称和 `/斜杠命令` 标识符。如果省略则默认为目录名 |
| `description` | string | 推荐 | 命令的功能说明。显示在自动补全中，并用于 Claude 的自动发现 |
| `argument-hint` | string | 否 | 自动补全时显示的参数提示（例如 `[issue-number]`、`[filename]`） |
| `disable-model-invocation` | boolean | 否 | 设为 `true` 可防止 Claude 自动调用此命令 |
| `user-invocable` | boolean | 否 | 设为 `false` 可从 `/` 菜单中隐藏 —— 命令仅作为背景知识存在 |
| `allowed-tools` | string | 否 | 当此命令处于活动状态时，无需权限提示即可使用的工具 |
| `model` | string | 否 | 运行此命令时使用的模型（例如 `haiku`、`sonnet`、`opus`） |
| `effort` | string | 否 | 调用时覆盖模型努力级别（`low`、`medium`、`high`、`max`） |
| `context` | string | 否 | 设为 `fork` 可在隔离的子代理上下文中运行命令 |
| `agent` | string | 否 | 当设置 `context: fork` 时的子代理类型（默认：`general-purpose`） |
| `hooks` | object | 否 | 作用于此命令的生命周期钩子 |

---

## ![官方](../!/tags/official.svg) **(64)**

| # | 命令 | 标签 | 描述 |
|---|------|------|------|
| 1 | `/login` | ![认证](https://img.shields.io/badge/Auth-2980B9?style=flat) | 通过 OAuth 进行 Claude Code 认证 |
| 2 | `/logout` | ![认证](https://img.shields.io/badge/Auth-2980B9?style=flat) | 从 Claude Code 登出 |
| 3 | `/upgrade` | ![认证](https://img.shields.io/badge/Auth-2980B9?style=flat) | 打开升级页面以切换到更高级的计划 |
| 4 | `/color [color\|default]` | ![配置](https://img.shields.io/badge/Config-F39C12?style=flat) | 设置当前会话的提示栏颜色 |
| 5 | `/config` | ![配置](https://img.shields.io/badge/Config-F39C12?style=flat) | 打开设置界面以调整主题、模型、输出风格和其他偏好设置。别名：`/settings` |
| 6 | `/keybindings` | ![配置](https://img.shields.io/badge/Config-F39C12?style=flat) | 自定义各上下文的键盘快捷键并创建组合键序列 |
| 7 | `/permissions` | ![配置](https://img.shields.io/badge/Config-F39C12?style=flat) | 查看或更新工具权限。别名：`/allowed-tools` |
| 8 | `/privacy-settings` | ![配置](https://img.shields.io/badge/Config-F39C12?style=flat) | 管理隐私和遥测偏好设置 |
| 9 | `/sandbox` | ![配置](https://img.shields.io/badge/Config-F39C12?style=flat) | 配置沙箱及依赖状态 |
| 10 | `/statusline` | ![配置](https://img.shields.io/badge/Config-F39C12?style=flat) | 设置 Claude Code 的状态栏 UI |
| 11 | `/stickers` | ![配置](https://img.shields.io/badge/Config-F39C12?style=flat) | 订购 Claude Code 贴纸 |
| 12 | `/terminal-setup` | ![配置](https://img.shields.io/badge/Config-F39C12?style=flat) | 在 IDE 终端中启用 shift+enter 换行 |
| 13 | `/theme` | ![配置](https://img.shields.io/badge/Config-F39C12?style=flat) | 更改颜色主题 |
| 14 | `/vim` | ![配置](https://img.shields.io/badge/Config-F39C12?style=flat) | 启用 vim 风格编辑模式 |
| 15 | `/voice` | ![配置](https://img.shields.io/badge/Config-F39C12?style=flat) | 切换按住说话的语音听写。需要 Claude.ai 账户 |
| 16 | `/context` | ![上下文](https://img.shields.io/badge/Context-8E44AD?style=flat) | 将当前上下文使用情况可视化为带 token 计数的彩色网格 |
| 17 | `/cost` | ![上下文](https://img.shields.io/badge/Context-8E44AD?style=flat) | 显示当前会话的 token 使用统计 |
| 18 | `/extra-usage` | ![上下文](https://img.shields.io/badge/Context-8E44AD?style=flat) | 配置订阅计划的按需付费超额计费 |
| 19 | `/insights` | ![上下文](https://img.shields.io/badge/Context-8E44AD?style=flat) | 生成分析 Claude Code 会话的报告，包括项目领域、交互模式和摩擦点 |
| 20 | `/stats` | ![上下文](https://img.shields.io/badge/Context-8E44AD?style=flat) | 可视化每日使用量、会话历史、连续使用天数和模型偏好 |
| 21 | `/status` | ![上下文](https://img.shields.io/badge/Context-8E44AD?style=flat) | 打开设置界面（状态标签页），显示版本、模型、账户和连接状态 |
| 22 | `/usage` | ![上下文](https://img.shields.io/badge/Context-8E44AD?style=flat) | 显示计划使用限制和速率限制状态（仅限订阅计划） |
| 23 | `/doctor` | ![调试](https://img.shields.io/badge/Debug-E74C3C?style=flat) | 检查 Claude Code 安装的健康状态 |
| 24 | `/feedback [description]` | ![调试](https://img.shields.io/badge/Debug-E74C3C?style=flat) | 生成用于报告错误或反馈的 GitHub issue URL。别名：`/bug` |
| 25 | `/help` | ![调试](https://img.shields.io/badge/Debug-E74C3C?style=flat) | 显示斜杠命令帮助 |
| 26 | `/release-notes` | ![调试](https://img.shields.io/badge/Debug-E74C3C?style=flat) | 显示最近的 Claude Code 发布说明 |
| 27 | `/tasks` | ![调试](https://img.shields.io/badge/Debug-E74C3C?style=flat) | 列出和管理后台任务 |
| 28 | `/copy [N]` | ![导出](https://img.shields.io/badge/Export-7F8C8D?style=flat) | 将最近一条（或第 N 条）助手回复复制到剪贴板。显示代码块的交互式选择器 |
| 29 | `/export [filename]` | ![导出](https://img.shields.io/badge/Export-7F8C8D?style=flat) | 将当前对话导出到文件或剪贴板 |
| 30 | `/agents` | ![扩展](https://img.shields.io/badge/Extensions-16A085?style=flat) | 管理自定义子代理 —— 查看、创建、编辑、删除 |
| 31 | `/chrome` | ![扩展](https://img.shields.io/badge/Extensions-16A085?style=flat) | 管理 Claude in Chrome 浏览器集成 |
| 32 | `/hooks` | ![扩展](https://img.shields.io/badge/Extensions-16A085?style=flat) | 管理工具事件的钩子配置 |
| 33 | `/ide` | ![扩展](https://img.shields.io/badge/Extensions-16A085?style=flat) | 连接到 IDE 集成 |
| 34 | `/mcp` | ![扩展](https://img.shields.io/badge/Extensions-16A085?style=flat) | 管理 MCP 服务器连接 |
| 35 | `/plugin` | ![扩展](https://img.shields.io/badge/Extensions-16A085?style=flat) | 管理 Claude Code 插件 |
| 36 | `/reload-plugins` | ![扩展](https://img.shields.io/badge/Extensions-16A085?style=flat) | 重新加载已安装的插件而无需重启 |
| 37 | `/skills` | ![扩展](https://img.shields.io/badge/Extensions-16A085?style=flat) | 列出可用的技能 |
| 38 | `/memory` | ![记忆](https://img.shields.io/badge/Memory-3498DB?style=flat) | 编辑 CLAUDE.md 记忆文件、启用或禁用自动记忆，以及查看自动记忆条目 |
| 39 | `/effort [low\|medium\|high\|max\|auto]` | ![模型](https://img.shields.io/badge/Model-E67E22?style=flat) | 设置模型努力级别 |
| 40 | `/fast` | ![模型](https://img.shields.io/badge/Model-E67E22?style=flat) | 切换快速模式 —— 同样的 Opus 4.6 模型，输出更快 |
| 41 | `/model` | ![模型](https://img.shields.io/badge/Model-E67E22?style=flat) | 切换模型（haiku、sonnet、opus）并调整努力级别 |
| 42 | `/passes [number]` | ![模型](https://img.shields.io/badge/Model-E67E22?style=flat) | 与朋友分享 Claude Code 免费周。仅当您的账户符合条件时可见 |
| 43 | `/plan` | ![模型](https://img.shields.io/badge/Model-E67E22?style=flat) | 进入只读规划模式 —— 建议方案而不进行更改 |
| 44 | `/add-dir` | ![项目](https://img.shields.io/badge/Project-27AE60?style=flat) | 向当前会话添加额外的工作目录 |
| 45 | `/diff` | ![项目](https://img.shields.io/badge/Project-27AE60?style=flat) | 打开交互式差异查看器，显示未提交的更改和每轮差异 |
| 46 | `/init` | ![项目](https://img.shields.io/badge/Project-27AE60?style=flat) | 使用 CLAUDE.md 指南初始化新项目 |
| 47 | `/pr-comments` | ![项目](https://img.shields.io/badge/Project-27AE60?style=flat) | 查看或回复拉取请求评论 |
| 48 | `/review` | ![项目](https://img.shields.io/badge/Project-27AE60?style=flat) | 已弃用 —— 请改装 `code-review` 插件 |
| 49 | `/security-review` | ![项目](https://img.shields.io/badge/Project-27AE60?style=flat) | 对当前更改运行聚焦安全审查 |
| 50 | `/desktop` | ![远程](https://img.shields.io/badge/Remote-5D6D7E?style=flat) | 在 Claude Code 桌面应用中继续当前会话。仅限 macOS 和 Windows。别名：`/app` |
| 51 | `/install-github-app` | ![远程](https://img.shields.io/badge/Remote-5D6D7E?style=flat) | 安装 GitHub 应用以进行 PR 关联工作流 |
| 52 | `/install-slack-app` | ![远程](https://img.shields.io/badge/Remote-5D6D7E?style=flat) | 安装 Slack 应用以接收通知和分享 |
| 53 | `/mobile` | ![远程](https://img.shields.io/badge/Remote-5D6D7E?style=flat) | 显示二维码以下载 Claude 移动应用。别名：`/ios`、`/android` |
| 54 | `/remote-control` | ![远程](https://img.shields.io/badge/Remote-5D6D7E?style=flat) | 使此会话可从 claude.ai 远程控制。别名：`/rc` |
| 55 | `/remote-env` | ![远程](https://img.shields.io/badge/Remote-5D6D7E?style=flat) | 检查或复制远程控制环境设置 |
| 56 | `/schedule [description]` | ![远程](https://img.shields.io/badge/Remote-5D6D7E?style=flat) | 创建、更新、列出或运行 Cloud 计划任务。Claude 会以对话方式引导您完成设置 |
| 57 | `/branch` | ![会话](https://img.shields.io/badge/Session-4A90D9?style=flat) | 将当前对话分叉到新会话。别名：`/fork` |
| 58 | `/btw <question>` | ![会话](https://img.shields.io/badge/Session-4A90D9?style=flat) | 提出一个快速的附带问题，而不添加到对话中 |
| 59 | `/clear` | ![会话](https://img.shields.io/badge/Session-4A90D9?style=flat) | 清除对话历史并释放上下文。别名：`/reset`、`/new` |
| 60 | `/compact [prompt]` | ![会话](https://img.shields.io/badge/Session-4A90D9?style=flat) | 压缩对话以释放上下文窗口。可选 prompt 参数用于聚焦压缩内容 |
| 61 | `/exit` | ![会话](https://img.shields.io/badge/Session-4A90D9?style=flat) | 退出 CLI。别名：`/quit` |
| 62 | `/rename <name>` | ![会话](https://img.shields.io/badge/Session-4A90D9?style=flat) | 重命名当前会话以便识别 |
| 63 | `/resume [session]` | ![会话](https://img.shields.io/badge/Session-4A90D9?style=flat) | 按 ID 或名称恢复之前的对话，或打开会话选择器。别名：`/continue` |
| 64 | `/rewind` | ![会话](https://img.shields.io/badge/Session-4A90D9?style=flat) | 将对话和/或代码回退到之前的状态，或从选定的消息开始摘要。别名：`/checkpoint` |

捆绑技能如 `/debug` 也可能出现在斜杠命令菜单中，但它们不是内置命令。

---

## 来源

- [Claude Code 斜杠命令](https://code.claude.com/docs/en/slash-commands)
- [Claude Code 交互模式](https://code.claude.com/docs/en/interactive-mode)
- [Claude Code 更新日志](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md)
