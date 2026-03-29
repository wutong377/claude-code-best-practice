# 定时任务实现

![最后更新](https://img.shields.io/badge/Last_Updated-Mar_10%2C_2026-white?style=flat&labelColor=555)

<table width="100%">
<tr>
<td><a href="../">← 返回 Claude Code 最佳实践</a></td>
<td align="right"><img src="../!/claude-jumping.svg" alt="Claude" width="60" /></td>
</tr>
</table>

---

<a href="#loop-demo"><img src="../!/tags/implemented-hd.svg" alt="已实现"></a>

`/loop` 技能用于按照 cron 间隔调度周期性任务。下面是 `/loop 1m "tell current time"` 的演示 —— 一个每分钟触发的简单周期性任务。

---

## Loop 演示

### 1. 调度任务

<p align="center">
  <img src="assets/impl-loop-1.png" alt="/loop 1m tell current time — 调度和 cron 设置" width="100%">
</p>

`/loop 1m "tell current time"` 解析间隔（`1m` → 每 1 分钟），创建 cron 任务，并确认调度计划。关键说明：

- Cron 的最小粒度是 **1 分钟** —— `1m` 映射为 `*/1 * * * *`
- 周期性任务 **3 天后自动过期**
- 任务是 **会话级别作用域** —— 仅存在于内存中，Claude 退出时停止
- 可随时使用 `cron cancel <job-id>` 取消

---

### 2. Loop 运行效果

<p align="center">
  <img src="assets/impl-loop-2.png" alt="每分钟触发的周期性任务" width="100%">
</p>

任务每分钟触发一次，执行 `date` 命令并报告当前时间。每次迭代都会异步触发 **UserPromptSubmit** 和 **Stop** 钩子 —— 这与本仓库中用于声音通知的钩子系统相同。

---

## ![如何使用](../!/tags/how-to-use.svg)

```bash
$ claude
> /loop 1m "tell current time"
> /loop 5m /simplify
> /loop 10m "check deploy status"
```

---

## ![如何实现](../!/tags/how-to-implement.svg)

`/loop` 是 Claude Code 内置技能 —— 无需设置。它在底层使用 cron 工具（`CronCreate`、`CronList`、`CronDelete`）来管理周期性调度。
