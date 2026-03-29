# 开发工作流变更日志

**状态说明：**

| 状态 | 含义 |
|------|------|
| `COMPLETE (原因)` | 操作已执行并成功解决 |
| `INVALID (原因)` | 发现内容不正确、不适用或为预期行为 |
| `ON HOLD (原因)` | 操作已推迟，等待外部依赖或用户决策 |

---

## [2026-03-19 05:25 PM PKT] 开发工作流更新

| # | 优先级 | 类型 | 操作 | 状态 |
|---|--------|------|------|------|
| 1 | 高 | 仓库变更 | 将 humanlayer 从纯文章仓库更改为 humanlayer/humanlayer（★ 10k，6 个代理，27 个命令） | COMPLETE（用户请求，仓库有实际实现） |
| 2 | 高 | 数量更新 | 添加 context-hub 的计数：0 个代理 · 7 个技能 · 7 个命令 | COMPLETE（之前显示 —） |
| 3 | 高 | 数量更新 | 添加 agent-os 的计数：0 个代理 · 0 个技能 · 5 个命令 | COMPLETE（之前显示 —） |
| 4 | 中 | 数量更新 | 更新 spec-kit 命令数从 14 到 9+（9 个核心，扩展为社区贡献） | COMPLETE（代理确认 9 个核心命令模板） |
| 5 | 中 | 数量更新 | 更新 OpenSpec 命令数从 10+ 到 11（确认确切数量） | COMPLETE（代理确认 11 个命令） |
| 6 | 中 | 数量更新 | 更新 gstack 从"21 个技能 · 21 个命令"到"21 个技能/命令"（技能作为命令接口） | COMPLETE（无独立 commands/ 目录，技能即命令） |
| 7 | 中 | 描述 | 为 context-hub、agent-os、humanlayer 添加独特性描述 | COMPLETE（之前显示通用描述） |
| 8 | 低 | 排序 | 将 humanlayer 从 ★ 1.6k 上移至 ★ 10k 位置（在 context-hub 之后） | COMPLETE（仓库变更导致星标数增加） |
| 9 | 低 | 报告更新 | 更新跨工作流分析报告"工作流一览"表，包含全部 9 个工作流 | COMPLETE（之前只有 6 个，现在包含按星标排序的全部 9 个） |

---

## [2026-03-19 05:29 PM PKT] 开发工作流更新

| # | 优先级 | 类型 | 操作 | 状态 |
|---|--------|------|------|------|
| 1 | 高 | 数量更新 | 更新 obra/superpowers 代理数从 7 到 5（v5.0.4 将审查循环合并为整体计划评估，移除 2 个隐式代理） | COMPLETE（已更新 README 表格和报告） |
| 2 | 高 | 数量更新 | 更新 obra/superpowers 技能数从 44+ 到 14 个核心（社区仓库 obra/superpowers-skills 于 2025 年 10 月归档） | COMPLETE（已更新 README 表格和报告） |
| 3 | 高 | 数量更新 | 更新 spec-kit：技能 10→0（v0.3.0 替换为预设系统），命令保持 9+ 并在报告中注明 22 个扩展 | COMPLETE（已更新 README 表格和报告） |
| 4 | 高 | 数量更新 | 更新 context-hub 计数从 7 个技能 · 7 个命令到：0 个代理 · 1 个技能 · 0 个命令 | COMPLETE（纠正了上次运行的不准确计数；仅 cli/skills/get-api-docs/ 中有 1 个 SKILL.md） |
| 5 | 中 | 星标更新 | 更新 spec-kit 星标从 78k 到 79k（显示 78.5k） | COMPLETE（已更新 README 表格和报告） |
| 6 | 中 | 数量更新 | agent-os 计数已在上次运行的 README 中：0 个代理 · 0 个技能 · 5 个命令 | COMPLETE（已验证计数匹配） |
| 7 | 中 | 星标更新 | 更新 agent-os 星标从 4.1k 到 4k（实际 4,100） | COMPLETE（已更新 README 表格和报告） |
| 8 | 中 | 报告更新 | 更新跨工作流分析报告，包含 obra、spec-kit、context-hub、agent-os 的当前计数 | COMPLETE（已更新工作流一览表） |
| 9 | 低 | 数量更新 | OpenSpec 命令：表格显示 11，研究发现 9-11 个（取决于计数方式） | INVALID（11 在发现范围内，保留当前值） |
| 10 | 低 | 独特性 | 更新 spec-kit 独特性描述，提及可插拔扩展/预设生态系统（v0.3.0） | COMPLETE（将"预实现门控"替换为"可插拔扩展/预设生态系统"） |

---

## [2026-03-20 08:37 AM PKT] 开发工作流更新

| # | 优先级 | 类型 | 操作 | 状态 |
|---|--------|------|------|------|
| 1 | 高 | 星标更新 | 更新 Superpowers ★ 从 98k 到 100k（实际 99,603 — 接近 100k 里程碑） | COMPLETE（已更新 README 表格） |
| 2 | 高 | 星标更新 | 更新 Everything Claude Code ★ 从 87k 到 89k（实际 88,580） | COMPLETE（已更新 README 表格） |
| 3 | 高 | 星标更新 | 更新 Get Shit Done ★ 从 35k 到 36k（实际 36,307） | COMPLETE（已更新 README 表格） |
| 4 | 高 | 数量更新 | 更新 Get Shit Done 命令数从 46 到 50（v1.26.0 新增 /gsd:ship、/gsd:next、/gsd:do、/gsd:ui-phase） | COMPLETE（已更新 README 表格） |
| 5 | 中 | 星标更新 | 更新 gstack ★ 从 26k 到 29k（实际 28,889 — v0.9.0 多 AI 扩展） | COMPLETE（已更新 README 表格） |
| 6 | 中 | 数量更新 | 更新 BMAD-METHOD 技能数从 43 到 42（v6.2.0 重计：30 个 bmm-skills + 12 个 core-skills） | COMPLETE（已更新 README 表格） |
| 7 | 低 | 排序 | 按计划类型分组重新排序表格（命令 → 代理 → 技能，组内按星标降序） | COMPLETE（命令：Spec Kit、OpenSpec、HumanLayer；代理：ECC、GSD；技能：Superpowers、BMAD、gstack） |

---

## [2026-03-21 09:20 PM PKT] 开发工作流更新

| # | 优先级 | 类型 | 操作 | 状态 |
|---|--------|------|------|------|
| 1 | 高 | 星标更新 | 更新 Superpowers ★ 从 100k 到 103k（实际 102,767） | COMPLETE（已更新 README 表格） |
| 2 | 高 | 星标更新 | 更新 Everything Claude Code ★ 从 89k 到 93k（实际 93,145） | COMPLETE（已更新 README 表格） |
| 3 | 高 | 数量更新 | 更新 ECC 代理数 25→28，命令数 57→59，技能数 108+→116（v1.9.0：选择性安装、ECC Tools Pro、12 种语言生态系统） | COMPLETE（已更新 README 表格） |
| 4 | 高 | 星标更新 | 更新 Get Shit Done ★ 从 36k 到 38k（实际 37,748） | COMPLETE（已更新 README 表格） |
| 5 | 高 | 数量更新 | 更新 GSD 代理数 16→18，命令数 50→52（v1.27.0：顾问模式、多仓库工作区、/gsd:fast、/gsd:review） | COMPLETE（已更新 README 表格） |
| 6 | 高 | 星标更新 | 更新 gstack ★ 从 29k 到 34k（实际 34,456 — v0.9.4 Codex 审查、Windows 11 支持） | COMPLETE（已更新 README 表格） |
| 7 | 高 | 架构 | 更新 BMAD 代理数从 9 到 0（v6.x 纯技能重写 — 代理角色现以技能形式实现在 bmm-skills/ 中） | COMPLETE（已更新 README 表格） |
| 8 | 中 | 星标更新 | 更新 BMAD ★ 从 41k 到 42k（实际 41,629） | COMPLETE（已更新 README 表格） |
| 9 | 中 | 星标更新 | 更新 OpenSpec ★ 从 32k 到 33k（实际 32,862） | COMPLETE（已更新 README 表格） |
| 10 | 中 | 排序 | 将 gstack（34k）上移至 OpenSpec（33k）之上 — 按星标降序排列 | COMPLETE（已更新 README 表格） |

---

## [2026-03-23 09:53 PM PKT] 开发工作流更新

| # | 优先级 | 类型 | 操作 | 状态 |
|---|--------|------|------|------|
| 1 | 高 | 星标更新 | 更新 Superpowers ★ 从 103k 到 107k（实际 107,308） | COMPLETE（已更新 README 表格） |
| 2 | 高 | 星标更新 | 更新 ECC ★ 从 93k 到 101k（实际 101,098 — 突破 100k 里程碑！） | COMPLETE（已更新 README 表格） |
| 3 | 高 | 数量更新 | 更新 ECC 命令数 59→60，技能数 116→125（v1.9.0 继续：新技能 pytorch-patterns、documentation-lookup、claude-devfleet、prompt-optimizer） | COMPLETE（已更新 README 表格） |
| 4 | 高 | 星标更新 | 更新 gstack ★ 从 34k 到 41k（实际 41,224 — v0.9.x 多 AI 扩展、CSO 安全审计） | COMPLETE（已更新 README 表格） |
| 5 | 高 | 数量更新 | 更新 gstack 技能数 21→27（新增 6 个：gstack-autoplan、gstack-benchmark、gstack-cso、gstack-design-consultation、gstack-office-hours、gstack-freeze/unfreeze） | COMPLETE（已更新 README 表格） |
| 6 | 高 | 排序 | 将 gstack（41k）上移至 GSD（40k）之上 — 按星标降序排列 | COMPLETE（已更新 README 表格） |
| 7 | 高 | 星标更新 | 更新 GSD ★ 从 38k 到 40k（实际 39,588） | COMPLETE（已更新 README 表格） |
| 8 | 高 | 数量更新 | 更新 GSD 命令数 52→57（v1.28.0：/gsd:forensics、/gsd:milestone-summary、/gsd:plant-seed、/gsd:profile-user、/gsd:workstreams） | COMPLETE（已更新 README 表格） |
| 9 | 中 | 星标更新 | 更新 Spec Kit ★ 从 79k 到 81k（实际 81,349 — v0.4.0 嵌入核心包、24 平台支持） | COMPLETE（已更新 README 表格） |
| 10 | 中 | 计划更新 | 更新 gstack 计划从 plan-eng-review 到 autoplan（更高级的编排器，按顺序读取 CEO、设计、工程审查） | COMPLETE（已更新 README 表格） |
| 11 | 低 | 数量更新 | 更新 OpenSpec 命令数 11→10（重计：/opsx:propose、apply、archive、new、continue、ff、verify、sync、bulk-archive、onboard） | COMPLETE（已更新 README 表格） |
| 12 | 低 | 数量纠正 | 纠正 OpenSpec 技能数 11→0（不存在 skills/ 或 .claude/skills/ 目录 — OpenSpec 是 CLI 工具，非技能型） | COMPLETE（已更新 README 表格） |

---

## [2026-03-24 08:12 PM PKT] 开发工作流更新

| # | 优先级 | 类型 | 操作 | 状态 |
|---|--------|------|------|------|
| 1 | 高 | 星标更新 | 更新 Superpowers ★ 从 107k 到 110k（实际 109,846） | COMPLETE（已更新 README 表格） |
| 2 | 高 | 星标更新 | 更新 ECC ★ 从 101k 到 104k（实际 103,960） | COMPLETE（已更新 README 表格） |
| 3 | 高 | 星标更新 | 更新 gstack ★ 从 41k 到 44k（实际 44,300 — v0.11.x 三重语音多模型审查） | COMPLETE（已更新 README 表格） |
| 4 | 高 | 排序 | 将 gstack（44k）上移至 BMAD（42k）之上 — 按星标降序排列 | COMPLETE（已更新 README 表格） |
| 5 | 高 | 数量更新 | 更新 BMAD 技能数从 42 到 44（重计：32 个 bmm-skills + 12 个 core-skills，含 3 个嵌套研究子技能） | COMPLETE（已更新 README 表格） |
| 6 | 高 | 数量更新 | 更新 gstack 技能数从 27 到 28（README 声明 28；已单独确认 27 个） | COMPLETE（已更新 README 表格） |
| 7 | 中 | 星标更新 | 更新 Spec Kit ★ 从 81k 到 82k（实际 81,780） | COMPLETE（已更新 README 表格） |
| 8 | 中 | 星标更新 | 更新 GSD ★ 从 40k 到 41k（实际 40,500） | COMPLETE（已更新 README 表格） |
| 9 | 中 | 星标更新 | 更新 OpenSpec ★ 从 33k 到 34k（实际 33,800） | COMPLETE（已更新 README 表格） |

---

## [2026-03-25 08:12 PM PKT] 开发工作流更新

| # | 优先级 | 类型 | 操作 | 状态 |
|---|--------|------|------|------|
| 1 | 高 | 星标更新 | 更新 Superpowers ★ 从 110k 到 112k（实际 112,163） | COMPLETE（已更新 README 表格） |
| 2 | 高 | 星标更新 | 更新 ECC ★ 从 104k 到 107k（实际 106,913） | COMPLETE（已更新 README 表格） |
| 3 | 高 | 数量更新 | 更新 ECC 命令数从 60 到 63（.claude/commands/ 新增 3 个：add-language-rules、database-migration、feature-development） | COMPLETE（已更新 README 表格） |
| 4 | 高 | 星标更新 | 更新 gstack ★ 从 44k 到 47k（实际 46,703 — 基础设施加固、测试覆盖率门控） | COMPLETE（已更新 README 表格） |
| 5 | 中 | 数量更新 | 更新 BMAD 技能数从 44 到 42（重计：30 个 bmm-skills + 12 个 core-skills；v6.2.1 合并了 2 个子技能） | COMPLETE（已更新 README 表格） |
| 6 | 低 | 数量更新 | 更新 gstack 技能数从 28 到 27（已确认 27 个根级目录；第 28 个可能是根级 SKILL.md 模板） | COMPLETE（已更新 README 表格） |
