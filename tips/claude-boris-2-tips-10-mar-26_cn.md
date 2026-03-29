# 代码审查与测试时计算 — Boris Cherny 的技巧分享

Boris Cherny（[@bcherny](https://x.com/bcherny)，Claude Code 创作者）于 2026 年 3 月 10 日分享的见解摘要。

<table width="100%">
<tr>
<td><a href="../">← 返回 Claude Code 最佳实践</a></td>
<td align="right"><img src="../!/claude-jumping.svg" alt="Claude" width="60" /></td>
</tr>
</table>

---

## 1/ 代码审查介绍

Claude Code 新功能：**代码审查（Code Review）**。一组智能体团队会对每个 PR 进行深度审查。

- 首先为 Anthropic 自家团队打造 — 今年每位工程师的代码产出提升了 **200%**，而审查成为了瓶颈
- Boris 已经使用了几周，发现它捕捉到了许多他原本不会注意到的真实 bug
- 当 PR 打开时，Claude 会派遣一组智能体来查找 bug

<a href="https://x.com/bcherny/status/2031089411820228645"><img src="assets/boris-10-mar-26/0.png" alt="Boris Cherny 宣布代码审查功能" width="50%" /></a>

---

## 2/ 测试时计算与多上下文窗口

粗略地说，你在编码问题上投入的 token 越多，结果就越好。Boris 将此称为**测试时计算（test time compute）**。

- 使用**独立的上下文窗口**会让结果更好 — 这正是子智能体（subagents）的工作原理，也是一个智能体可能引入 bug 而另一个（使用完全相同的模型）能发现它们的原因
- 这与工程团队类似：如果 Boris 引入了一个 bug，他的同事在审查代码时可能比他自己更可靠地发现它
- 在理想情况下，智能体最终可能会写出完美的无 bug 代码 — 但在此之前，**多个不相关的上下文窗口**往往是一个好的方法

<a href="https://x.com/bcherny/status/2031151689219321886"><img src="assets/boris-10-mar-26/1.png" alt="Boris Cherny 谈测试时计算" width="50%" /></a>

---

## 来源

- [Boris Cherny (@bcherny) on X — 2026 年 3 月 10 日](https://x.com/bcherny)
