# 我如何使用 Claude Code — Boris Cherny 的 13 个技巧

本文总结了 Claude Code 创作者 Boris Cherny ([@bcherny](https://x.com/bcherny)) 于 2026 年 1 月 3 日分享的设置技巧。

<table width="100%">
<tr>
<td><a href="../">← 返回 Claude Code 最佳实践</a></td>
<td align="right"><img src="../!/claude-jumping.svg" alt="Claude" width="60" /></td>
</tr>
</table>

---

## 背景

Boris 分享了他个人的 Claude Code 设置，并指出它是"令人惊讶的原生配置"—— Claude Code 开箱即用效果就很好，所以他并没有做太多自定义。不存在所谓的"正确使用方式"：团队特意将其设计成可以随心所欲地使用、自定义和修改。Claude Code 团队的每个人使用方式都大相径庭。

<a href="https://x.com/bcherny/status/2007179832300581177"><img src="assets/boris-3-jan-26/0.png" alt="Boris Cherny 介绍推文" width="50%" /></a>

---

## 1/ 并行运行 5 个 Claude

在终端中并行运行 5 个 Claude。将你的标签页编号为 1–5，并使用系统通知来了解何时某个 Claude 需要输入。

参见：[终端设置文档](https://code.claude.com/docs/en/terminal)

<a href="https://x.com/bcherny/status/2007179833990885678"><img src="assets/boris-3-jan-26/1.png" alt="并行运行 5 个 Claude" width="50%" /></a>

---

## 2/ 使用 claude.ai/code 实现更多并行

在 claude.ai/code 上并行运行 5–10 个 Claude，与你的本地 Claude 并行。使用 `claude.ai/code` 将本地会话交接给网页会话，在 Chrome 中手动启动会话，并在两者之间来回切换。

<a href="https://x.com/bcherny/status/2007179836704600237"><img src="assets/boris-3-jan-26/2.png" alt="claude.ai/code 并行" width="50%" /></a>

---

## 3/ 所有任务都使用带思考模式的 Opus

所有任务都使用带思考模式的 Opus 4.5。这是 Boris 用过的最好的编程模型——虽然它比 Sonnet 更大更慢，但因为你需要引导它的次数更少，而且它更擅长使用工具，最终几乎总是比使用更小的模型更快。

<a href="https://x.com/bcherny/status/2007179838864666847"><img src="assets/boris-3-jan-26/3.png" alt="带思考模式的 Opus" width="50%" /></a>

---

## 4/ 与团队共享单个 CLAUDE.md

为仓库共享单个 `CLAUDE.md`。将其提交到 git，让整个团队每周多次贡献内容。每当 Claude 做错了什么，就把它添加到 `CLAUDE.md`，这样 Claude 下次就知道不要这样做了。

<a href="https://x.com/bcherny/status/2007179840848597422"><img src="assets/boris-3-jan-26/4.png" alt="共享 CLAUDE.md" width="50%" /></a>

---

## 5/ 在 PR 上 @claude 来更新 CLAUDE.md

在代码审查期间，在你同事的 PR 上标记 `@claude`，作为 PR 的一部分向 `CLAUDE.md` 添加内容。使用 Claude Code GitHub action ([install-@hub-action](https://github.com/apps/claude)) 来实现——这是 Boris 版本的复利工程。

<a href="https://x.com/bcherny/status/2007179842928947333"><img src="assets/boris-3-jan-26/5.png" alt="在 PR 上 @claude" width="50%" /></a>

---

## 6/ 大多数会话从计划模式开始

大多数会话从计划模式开始（按两次 shift+tab）。如果目标是写一个 Pull Request，使用计划模式并与 Claude 反复讨论，直到你满意它的计划。然后，切换到自动接受编辑模式，Claude 通常可以一次性完成。一个好的计划非常重要。

<a href="https://x.com/bcherny/status/2007179845336527000"><img src="assets/boris-3-jan-26/6.png" alt="计划模式" width="50%" /></a>

---

## 7/ 使用斜杠命令处理内部循环工作流

为每天重复多次的每个"内部循环"工作流使用斜杠命令。这可以避免重复提示，并让 Claude 也能使用这些工作流。命令提交到 git 并存放在 `.claude/commands/` 中。

示例：`/commit-push-pr` — 提交、推送并打开一个 PR。

<a href="https://x.com/bcherny/status/2007179847949500714"><img src="assets/boris-3-jan-26/7.png" alt="斜杠命令" width="50%" /></a>

---

## 8/ 使用子代理自动化常见工作流

定期使用几个子代理：`code-simplifier` 在 Claude 完成工作后简化代码，`verify-app` 有端到端测试 Claude Code 的详细说明，等等。把子代理看作是自动化最常见的工作流——类似于斜杠命令。

子代理存放在 `.claude/agents/` 中。

<a href="https://x.com/bcherny/status/2007179850139000872"><img src="assets/boris-3-jan-26/8.png" alt="子代理" width="50%" /></a>

---

## 9/ 使用 PostToolUse 钩子自动格式化代码

使用 `PostToolUse` 钩子来格式化 Claude 的代码。Claude 通常开箱即用地生成格式良好的代码，钩子处理剩下的 10%，以避免后续 CI 中的格式错误。

```json
"PostToolUse": [
  {
    "matcher": "Write|Edit",
    "hooks": [
      {
        "type": "command",
        "command": "bun run format || true"
      }
    ]
  }
]
```

<a href="https://x.com/bcherny/status/2007179852047335529"><img src="assets/boris-3-jan-26/9.png" alt="PostToolUse 格式化钩子" width="50%" /></a>

---

## 10/ 预先允许权限而不是使用 --dangerously-skip-permissions

不要使用 `--dangerously-skip-permissions`。相反，使用 `/permissions` 预先允许你环境中已知安全的常见 bash 命令，以避免不必要的权限提示。其中大多数提交到 `.claude/settings.json` 并与团队共享。

<a href="https://x.com/bcherny/status/2007179854077407667"><img src="assets/boris-3-jan-26/10.png" alt="预先允许权限" width="50%" /></a>

---

## 11/ 通过 MCP 让 Claude 使用你所有的工具

Claude Code 使用你所有的工具。它经常搜索和发布到 Slack（通过 MCP 服务器），运行 BigQuery 查询来回答分析问题（使用 `bq` CLI），从 Sentry 获取错误日志等。Slack MCP 配置提交到 `.mcp.json` 并与团队共享。

<a href="https://x.com/bcherny/status/2007179856266789204"><img src="assets/boris-3-jan-26/11.png" alt="MCP 工具" width="50%" /></a>

---

## 12/ 使用后台代理验证长时间运行的任务

对于非常长时间运行的任务，可以 (a) 提示 Claude 在完成后用后台代理验证其工作，(b) 使用代理 Stop 钩子更确定性地执行此操作，或 (c) 使用 ralph-wiggum 插件（最初由 @GeoffreyHuntley 构思）。

<a href="https://x.com/bcherny/status/2007179858435281082"><img src="assets/boris-3-jan-26/12.png" alt="长时间运行任务验证" width="50%" /></a>

---

## 13/ 给 Claude 一个验证其工作的方法

这可能是从 Claude Code 获得出色结果的最重要一点——给 Claude 一个验证其工作的方法。如果 Claude 有这个反馈循环，最终结果的质量将提高 2–3 倍。

Claude 会测试 Boris 提交的每一个更改。

<a href="https://x.com/bcherny/status/2007179861115511237"><img src="assets/boris-3-jan-26/13.png" alt="给 Claude 一个验证方法" width="50%" /></a>

---

## 来源

- [Boris Cherny (@bcherny) 在 X 上 — 2026 年 1 月 3 日](https://x.com/bcherny/status/2007179832300581177)
