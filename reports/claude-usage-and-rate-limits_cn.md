# Claude Code：使用量、速率限制与额外使用量

了解 Claude Code 中的使用量限制如何工作，以及在达到限制时如何继续工作。

<table width="100%">
<tr>
<td><a href="../">← 返回 Claude Code 最佳实践</a></td>
<td align="right"><img src="../!/claude-jumping.svg" alt="Claude" width="60" /></td>
</tr>
</table>

---

## 概述

Claude Code 订阅计划（Pro、Max 5x、Max 20x）具有使用量限制，该限制在滚动时间窗口内重置。三个内置斜杠命令可帮助您监控和管理使用量：

| 命令 | 描述 | 适用对象 |
|---------|-------------|--------------|
| `/usage` | 查看计划限制和速率限制状态 | Pro、Max 5x、Max 20x |
| `/extra-usage` | 在达到限制时配置按量付费溢出 | Pro、Max 5x、Max 20x |
| `/cost` | 显示当前会话的 Token 使用量和支出 | API 密钥用户 |

---

## `/usage` — 查看您的限制

显示您当前计划的使用量限制和速率限制状态。适用于在达到限制前检查剩余容量。

---

## `/extra-usage` — 超过限制后继续工作

`/extra-usage` 命令用于配置**按量付费溢出计费**，这样当您达到计划的速率限制时，Claude Code 可以无缝继续工作，而不是被阻止。

### 工作原理

1. 您达到计划的速率限制（限制每 5 小时重置）
2. 如果已启用额外使用量且有可用资金，Claude Code 将无中断地继续工作
3. 溢出 Token 按**标准 API 费率**计费，与您的订阅费用分开

### 设置方法

CLI 中的 `/extra-usage` 命令将引导您完成配置。您也可以在 claude.ai 网站的 **Settings > Usage** 页面进行配置：

1. 启用额外使用量
2. 添加支付方式
3. 设置**月度支出上限**（或选择无限制）
4. 可选择添加**预付资金**，并在余额低于阈值时自动充值

### 关键细节

| 细节 | 值 |
|--------|-------|
| 每日赎回限额 | $2,000/天 |
| 计费方式 | 与订阅分开，按标准 API 费率计算 |
| 限制重置窗口 | 每 5 小时 |

### 已知问题

截至 2026 年 2 月，`/extra-usage` CLI 命令处于[未文档化状态](https://github.com/anthropics/claude-code/issues/12396)，可能会打开登录窗口但没有清晰的配置选项。目前通过 **claude.ai 网页界面**配置是更可靠的方式。

---

## `/cost` — 会话支出（API 用户）

对于使用 API 密钥（而非订阅计划）进行身份验证的用户，`/cost` 显示：

- 当前会话的总成本
- API 持续时间和实际耗时
- Token 使用量明细
- 代码变更记录

此命令与 Pro/Max 订阅用户无关。

---

## 快速模式与额外使用量

快速模式（`/fast`）使用 Claude Opus 4.6 并提供更快的输出。它与额外使用量有特殊的计费关系：

- 快速模式的使用量**始终从第一个 Token 开始就计入额外使用量**
- 即使您的订阅计划中还有剩余使用量也是如此
- 快速模式不会消耗您计划中包含的速率限制

这意味着您需要启用额外使用量并有资金才能使用 `/fast`。

---

## CLI 启动标志

两个与使用量预算相关的启动标志（仅限 API 密钥用户，打印模式）：

| 标志 | 描述 |
|------|-------------|
| `--max-budget-usd <AMOUNT>` | 停止前 API 调用的最大美元金额 |
| `--max-turns <NUMBER>` | 限制智能体轮次数量 |

完整列表请参阅 [CLI 启动标志参考](claude-cli-startup-flags.md)。

---

## 来源

- [Extra usage for paid Claude plans — Claude Help Center](https://support.claude.com/en/articles/12429409-extra-usage-for-paid-claude-plans)
- [Using Claude Code with your Pro or Max plan — Claude Help Center](https://support.claude.com/en/articles/11145838-using-claude-code-with-your-pro-or-max-plan)
- [/extra-usage slash command is undocumented — GitHub Issue #12396](https://github.com/anthropics/claude-code/issues/12396)
- [Claude Code CLI Reference](https://code.claude.com/docs/en/cli-reference)
