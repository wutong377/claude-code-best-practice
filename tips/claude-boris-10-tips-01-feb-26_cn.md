# 使用 Claude Code 的 10 个技巧 — 来自 Claude Code 团队

Claude Code 创建者 Boris Cherny ([@bcherny](https://x.com/bcherny)) 于 2026 年 2 月 1 日分享的团队技巧摘要。

<table width="100%">
<tr>
<td><a href="../">← 返回 Claude Code 最佳实践</a></td>
<td align="right"><img src="../!/claude-jumping.svg" alt="Claude" width="60" /></td>
</tr>
</table>

---

## 背景

Boris 分享了直接来自 Claude Code 团队的使用技巧。团队使用 Claude 的方式与 Boris 个人使用的方式有所不同。请记住：没有一种"正确"的使用 Claude Code 的方式 — 每个人的设置都不同。你应该通过实验来找到适合自己的方法！

<a href="https://x.com/bcherny/status/2017742741636321619"><img src="assets/boris-1-feb-26/0.png" alt="Boris Cherny intro tweet" width="50%" /></a>

---

## 1/ 并行处理更多任务

同时启动 3-5 个 git worktree，每个运行自己的 Claude 会话。这是最大的生产力提升，也是团队的首选技巧。就个人而言，Boris 使用多个 git checkout，但大多数 Claude Code 团队成员更喜欢 worktree — 这就是 `@amorisscode` 在 Claude Desktop 应用中构建原生支持的原因！

有些人还会为他们的 worktree 命名并设置 shell 别名（`2a`、`2b`、`2c`），这样就可以一键在它们之间切换。还有人专门有一个"分析" worktree，只用于读取日志和运行 BigQuery。

参见：[Worktrees 文档](https://code.claude.com/docs/en/common...)

<a href="https://x.com/bcherny/status/2017742743125299476"><img src="assets/boris-1-feb-26/1.png" alt="Do more in parallel" width="50%" /></a>

---

## 2/ 每个复杂任务都从计划模式开始

把精力集中在计划上，这样 Claude 就能一次性完成实现。

有人让一个 Claude 编写计划，然后启动第二个 Claude 以资深工程师的身份来审查它。

还有人说，一旦事情出问题，他们就切回计划模式重新规划。不要硬撑。他们还明确告诉 Claude 进入计划模式进行验证步骤，而不仅仅是在构建时。

<a href="https://x.com/bcherny/status/2017742745365057733"><img src="assets/boris-1-feb-26/2.png" alt="Start every complex task in plan mode" width="50%" /></a>

---

## 3/ 投入时间完善你的 CLAUDE.md

每次修正后，以这句话结尾："更新你的 CLAUDE.md，这样你就不会再犯那个错误了。"Claude 非常擅长为自己编写规则。

随着时间推移，要毫不留情地编辑你的 `CLAUDE.md`。持续迭代，直到 Claude 的错误率明显下降。

有位工程师让 Claude 为每个任务/项目维护一个笔记目录，每次 PR 后更新。然后他们在 `CLAUDE.md` 中指向它。

<a href="https://x.com/bcherny/status/2017742747067945390"><img src="assets/boris-1-feb-26/3.png" alt="Invest in your CLAUDE.md" width="50%" /></a>

---

## 4/ 创建自己的技能并提交到 Git

在每个项目中复用。来自团队的技巧：

- 如果你每天做某件事超过一次，就把它变成一个技能或命令
- 构建一个 `/techdebt` 斜杠命令，在每次会话结束时运行它来发现并消除重复代码
- 设置一个斜杠命令，将 7 天的 Slack、GDrive、Asana 和 GitHub 同步到一个上下文汇总中
- 构建分析工程师风格的代理，用于编写 dbt 模型、审查代码和在开发环境中测试更改

参见：[使用技能扩展 Claude — Claude Code 文档](https://code.claude.com/docs/en/skills)

<a href="https://x.com/bcherny/status/2017742748984742078"><img src="assets/boris-1-feb-26/4.png" alt="Create your own skills" width="50%" /></a>

---

## 5/ Claude 自己修复大多数 Bug

团队的做法是：

启用 Slack MCP，然后将 Slack bug 讨论贴到 Claude 中，只说"修复"。无需上下文切换。

或者，直接说"去修复失败的 CI 测试。"不要事无巨细地管理怎么做。

让 Claude 查看 docker 日志来排查分布式系统问题 — 它在这方面的能力出人意料地强。

<a href="https://x.com/bcherny/status/2017742750473720121"><img src="assets/boris-1-feb-26/5.png" alt="Claude fixes most bugs by itself" width="50%" /></a>

---

## 6/ 提升你的提示技巧

a. **挑战 Claude。**说"严格审查这些更改，在我通过你的测试之前不要创建 PR。"让 Claude 成为你的审查者。或者，说"向我证明这是有效的"，让 Claude 比较 main 分支和你的功能分支之间的行为差异。

b. **在一个平庸的修复之后，**说："根据你现在知道的一切，放弃这个方案，实现一个优雅的解决方案。"

c. **编写详细的规格说明，**在交接工作之前减少歧义。你越具体，输出就越好。

<a href="https://x.com/bcherny/status/2017742752566632544"><img src="assets/boris-1-feb-26/6.png" alt="Level up your prompting" width="50%" /></a>

---

## 7/ 终端和环境设置

团队喜欢 Ghostty！很多人喜欢它的同步渲染、24 位颜色和正确的 unicode 支持。

为了更轻松地管理多个 Claude 会话，使用 `/statusline` 自定义你的状态栏，始终显示上下文使用量和当前 git 分支。许多人还会给终端标签设置颜色编码和命名，有时使用 tmux — 每个标签对应一个任务/worktree。

使用语音输入。你的说话速度是打字的 3 倍，因此你的提示会变得更加详细。（在 macOS 上连按两次 fn 键）

参见：[终端设置文档](https://code.claude.com/docs/en/termin...)

<a href="https://x.com/bcherny/status/2017742753971769626"><img src="assets/boris-1-feb-26/7.png" alt="Terminal and environment setup" width="50%" /></a>

---

## 8/ 使用子代理

a. 在任何你希望 Claude 投入更多计算资源的请求后附加"使用子代理"。

b. 将单个任务委托给子代理，以保持主代理的上下文窗口清洁和专注。

c. 通过 hook 将权限请求路由到 Opus 4.5 — 让它扫描攻击并自动批准安全的请求。参见：[Hooks 文档](https://code.claude.com/docs/en/hooks#...)

<a href="https://x.com/bcherny/status/2017742755737555434"><img src="assets/boris-1-feb-26/8.png" alt="Use subagents" width="50%" /></a>

---

## 9/ 使用 Claude 进行数据和分析

让 Claude Code 使用 "bq" CLI 即时拉取和分析指标。团队在代码库中有一个 BigQuery 技能，每个人都在 Claude Code 中直接使用它进行分析查询。就个人而言，Boris 已经 6 个多月没有写过一行 SQL 了。

这适用于任何具有 CLI、MCP 或 API 的数据库。

<a href="https://x.com/bcherny/status/2017742757666902374"><img src="assets/boris-1-feb-26/9.png" alt="Use Claude for data and analytics" width="50%" /></a>

---

## 10/ 使用 Claude 学习

团队使用 Claude Code 学习的几个技巧：

a. 在 `/config` 中启用"解释性"或"学习"输出风格，让 Claude 解释其更改背后的"原因"。

b. 让 Claude 生成一个可视化 HTML 演示文稿来解释不熟悉的代码。它制作的幻灯片出人意料地好！

c. 让 Claude 绘制新协议和代码库的 ASCII 图表，帮助你理解它们。

d. 构建一个间隔重复学习技能：你解释你的理解，Claude 提出后续问题来填补空白，并存储结果。

<a href="https://x.com/bcherny/status/2017742759218794768"><img src="assets/boris-1-feb-26/10.png" alt="Learning with Claude" width="50%" /></a>

---

## 来源

- [Boris Cherny (@bcherny) 在 X 上 — 2026 年 2 月 1 日](https://x.com/bcherny/status/2017742741636321619)
