# Squash 合并 & PR 规模分布 — Boris Cherny 的技巧分享

本文总结了 Claude Code 创造者 Boris Cherny ([@bcherny](https://x.com/bcherny)) 于 2026 年 3 月 25 日分享的见解。

<table width="100%">
<tr>
<td><a href="../">← 返回 Claude Code 最佳实践</a></td>
<td align="right"><img src="../!/claude-jumping.svg" alt="Claude" width="60" /></td>
</tr>
</table>

---

## 1/ 单日 266 次贡献 — 始终使用 Squash

Boris 分享了他的 GitHub 贡献图，显示 **3 月 24 日有 266 次贡献** — 来自 **141 个 PR，全部采用 squash 合并**，每个 PR 中位数 **118 行**。

- Squash 合并将分支的所有提交合并为目标分支上的单个提交 — 保持历史记录整洁且线性
- 每个 PR = 一个提交，便于回滚整个功能，也简化了 `git bisect` 操作
- 在高速 AI 辅助工作流中（每日 141 个 PR），squash 是务实之选 — 分支内的"修复 lint"、"尝试这个"等零散提交只是噪音

<a href="https://x.com/bcherny/status/2038552880018538749"><img src="assets/boris-25-mar-26/1.png" alt="Boris Cherny — 266 次贡献，始终使用 squash" width="50%" /></a>

---

## 2/ PR 规模分布 — 保持 PR 小巧

Boris 分享了这 141 个 PR 的规模分布，总计 **45,032 行变更**（新增 + 删除）：

| 指标 | 行数（新增+删除） | 含义 |
|--------|---------------:|---------|
| **p50** | **118** | 中位数 PR 规模 — 一半的 PR 不超过 118 行 |
| p90 | 498 | 90% 的 PR 低于 500 行 |
| **p99** | **2,978** | 仅约 1 个 PR 超过约 3K 行 |
| min | 2 | 最小 PR — 快速的 2 行修复 |
| max | 10,459 | 最大单个 PR — 可能是迁移或生成代码 |

- **中位数 118 行**意味着大多数 PR 都很聚焦且易于审查，即使每日 141 个 PR 也是如此
- 分布呈明显的右偏态 — 偶尔的大型 PR 不可避免（批量重命名、迁移），但常态是紧凑的
- 小型 PR 降低合并冲突风险、更易于审查，与 squash 合并完美搭配，便于干净地回滚

<a href="https://x.com/bcherny/status/2038552880018538749"><img src="assets/boris-25-mar-26/2.png" alt="Boris Cherny — PR 规模分布表" width="50%" /></a>

---

## 来源

- [Boris Cherny (@bcherny) 于 X — 2026 年 3 月 25 日](https://x.com/bcherny)
