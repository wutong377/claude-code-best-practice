# Claude Code 的 12 种自定义方式 — Boris Cherny 的技巧分享

本文总结了 Claude Code 创作者 Boris Cherny ([@bcherny](https://x.com/bcherny)) 于 2026 年 2 月 12 日分享的自定义技巧。

<table width="100%">
<tr>
<td><a href="../">← 返回 Claude Code 最佳实践</a></td>
<td align="right"><img src="../!/claude-jumping.svg" alt="Claude" width="60" /></td>
</tr>
</table>

---

## 背景

Boris Cherny 强调，可定制性是工程师们最喜欢 Claude Code 的特性之一 — 包括钩子、插件、LSP、MCP、技能、努力程度、自定义代理、状态栏、输出样式等等。他分享了 12 种开发者和团队正在使用的实用自定义方式。

<a href="https://x.com/bcherny/status/2021699851499798911"><img src="assets/boris-12-feb-26/0.webp" alt="Boris Cherny 开场推文" width="50%" /></a>

---

## 1/ 配置终端

设置终端以获得最佳 Claude Code 体验：

- **主题**：运行 `/config` 设置明/暗模式
- **通知**：为 iTerm2 启用通知，或使用自定义通知钩子
- **换行**：如果在 IDE 终端、Apple Terminal、Warp 或 Alacritty 中使用 Claude Code，运行 `/terminal-setup` 启用 shift+enter 换行功能（这样就不需要输入 `\`）
- **Vim 模式**：运行 `/vim`

<a href="https://x.com/bcherny/status/2021699859359883608"><img src="assets/boris-12-feb-26/1.webp" alt="配置终端" width="50%" /></a>

---

## 2/ 调整努力程度

运行 `/model` 选择你偏好的努力级别：

- **低（Low）** — 更少的 token，更快的响应
- **中（Medium）** — 平衡的行为
- **高（High）** — 更多的 token，更高的智能

Boris 的偏好：所有任务都使用高。

<a href="https://x.com/bcherny/status/2021699860869902424"><img src="assets/boris-12-feb-26/2.webp" alt="调整努力程度" width="50%" /></a>

---

## 3/ 安装插件、MCP 和技能

插件让你可以安装 LSP（支持所有主流语言）、MCP、技能、代理和自定义钩子。

可以从官方 Anthropic 插件市场安装，也可以为你的公司创建自己的市场。将 `settings.json` 提交到代码库，即可为你的团队自动添加市场。

运行 `/plugin` 开始使用。

<a href="https://x.com/bcherny/status/2021699862522364149"><img src="assets/boris-12-feb-26/3.webp" alt="安装插件、MCP 和技能" width="50%" /></a>

---

## 4/ 创建自定义代理

在 `.claude/agents` 中放置 `.md` 文件即可创建自定义代理。每个代理可以有自定义的名称、颜色、工具集、预设允许和禁止的工具、权限模式以及模型。

你也可以使用 `settings.json` 中的 `"agent"` 字段或 `--agent` 标志来设置主会话的默认代理。

运行 `/agents` 开始使用。

<a href="https://x.com/bcherny/status/2021700144039903699"><img src="assets/boris-12-feb-26/4.webp" alt="创建自定义代理" width="50%" /></a>

---

## 5/ 预批准常用权限

Claude Code 使用结合了提示注入检测、静态分析、沙箱和人工监督的权限系统。

开箱即用，一小部分安全的命令已被预批准。要预批准更多命令，运行 `/permissions` 并添加到允许和阻止列表。将这些设置提交到团队的 `settings.json` 中。

支持完整的通配符语法 — 例如 `Bash(bun run *)` 或 `Edit(/docs/**)`。

<a href="https://x.com/bcherny/status/2021700332292911228"><img src="assets/boris-12-feb-26/5.webp" alt="预批准常用权限" width="50%" /></a>

---

## 6/ 启用沙箱

选择启用 Claude Code 的开源沙箱运行时，以提高安全性并减少权限提示。

运行 `/sandbox` 启用它。沙箱在你的机器上运行，支持文件和网络隔离。

<a href="https://x.com/bcherny/status/2021700506465579443"><img src="assets/boris-12-feb-26/6.webp" alt="启用沙箱" width="50%" /></a>

---

## 7/ 添加状态栏

自定义状态栏显示在编辑器正下方，展示模型、目录、剩余上下文、成本以及你在工作时想看到的任何其他信息。

每个团队成员可以有不同的状态栏。使用 `/statusline` 让 Claude 根据你的 `.bashrc`/`.zshrc` 生成一个。

<a href="https://x.com/bcherny/status/2021700784019452195"><img src="assets/boris-12-feb-26/7.webp" alt="添加状态栏" width="50%" /></a>

---

## 8/ 自定义快捷键

Claude Code 中的每个快捷键都是可自定义的。运行 `/keybindings` 重新映射任意按键。设置会实时重载，你可以立即看到效果。

<a href="https://x.com/bcherny/status/2021700883873165435"><img src="assets/boris-12-feb-26/8.webp" alt="自定义快捷键" width="50%" /></a>

---

## 9/ 设置钩子

钩子让你可以确定性挂钩到 Claude 的生命周期：

- 自动将权限请求路由到 Slack 或 Opus
- 当 Claude 到达一轮结束时提醒它继续（甚至可以启动代理或使用提示来决定 Claude 是否应该继续）
- 预处理或后处理工具调用，例如添加你自己的日志

让 Claude 添加一个钩子来开始使用。

<a href="https://x.com/bcherny/status/2021701059253874861"><img src="assets/boris-12-feb-26/9.webp" alt="设置钩子" width="50%" /></a>

---

## 10/ 自定义加载动画动词

自定义你的加载动画动词，添加或替换默认列表为你自己的动词。将 `settings.json` 提交到版本控制，与你的团队共享动词。

<a href="https://x.com/bcherny/status/2021701145023197516"><img src="assets/boris-12-feb-26/10.webp" alt="自定义加载动画动词" width="50%" /></a>

---

## 11/ 使用输出样式

运行 `/config` 并设置输出样式，让 Claude 使用不同的语气或格式回复。

- **解释型（Explanatory）** — 推荐在熟悉新代码库时使用，让 Claude 在工作时解释框架和代码模式
- **学习型（Learning）** — 让 Claude 指导你进行代码修改
- **自定义（Custom）** — 创建自定义输出样式来调整 Claude 的语气

<a href="https://x.com/bcherny/status/2021701379409273093"><img src="assets/boris-12-feb-26/11.webp" alt="使用输出样式" width="50%" /></a>

---

## 12/ 自定义一切！

Claude Code 开箱即用效果很好，但当你进行自定义时，请将 `settings.json` 提交到 git，这样你的团队也能受益。配置支持多个层级：

- 代码库级别
- 子文件夹级别
- 个人级别
- 企业级策略

拥有 37 项设置和 84 个环境变量（在 `settings.json` 中使用 `"env"` 字段以避免包装脚本），你想要的任何行为很可能都是可配置的。

<a href="https://x.com/bcherny/status/2021701636075458648"><img src="assets/boris-12-feb-26/12.webp" alt="自定义一切" width="50%" /></a>

---

## 来源

- [Boris Cherny (@bcherny) on X — 2026 年 2 月 12 日](https://x.com/bcherny)
- [Claude Code 终端设置文档](https://code.claude.com/docs/en/terminal)
- [Claude Code 插件与发现文档](https://code.claude.com/docs/en/discover-plugins)
- [Claude Code 子代理文档](https://code.claude.com/docs/en/sub-agents)
- [Claude Code 权限文档](https://code.claude.com/docs/en/permissions)
- [Claude Code 沙箱文档](https://code.claude.com/docs/en/sandbox)
- [Claude Code 状态栏文档](https://code.claude.com/docs/en/statusline)
- [Claude Code 快捷键文档](https://code.claude.com/docs/en/keybindings)
- [Claude Code 钩子参考](https://code.claude.com/docs/en/hooks)
- [Claude Code 输出样式文档](https://code.claude.com/docs/en/output-styles)
- [Claude Code 设置文档](https://code.claude.com/docs/en/settings)
