# 命令实现

![最后更新](https://img.shields.io/badge/Last_Updated-Mar_02%2C_2026-white?style=flat&labelColor=555)

<table width="100%">
<tr>
<td><a href="../">← 返回 Claude Code 最佳实践</a></td>
<td align="right"><img src="../!/claude-jumping.svg" alt="Claude" width="60" /></td>
</tr>
</table>

---

<a href="#weather-orchestrator"><img src="../!/tags/implemented-hd.svg" alt="已实现"></a>

天气编排器命令在本仓库中作为 **命令 → 智能体 → 技能** 架构模式的入口点实现，演示了命令如何编排多步骤工作流。

---

## Weather Orchestrator（天气编排器）

**文件**: [`.claude/commands/weather-orchestrator.md`](../.claude/commands/weather-orchestrator.md)

```yaml
---
description: 获取迪拜天气数据并创建 SVG 天气卡片
model: haiku
---

# Weather Orchestrator 命令

获取迪拜（阿联酋）的当前温度并创建可视化的 SVG 天气卡片。

## 工作流

### 步骤 1：询问用户偏好
使用 AskUserQuestion 工具询问用户希望以摄氏度还是华氏度显示温度。

### 步骤 2：获取天气数据
使用 Agent 工具调用天气智能体：
- subagent_type: weather-agent
- prompt: 获取迪拜（阿联酋）的当前温度，单位为 [unit]...

### 步骤 3：创建 SVG 天气卡片
使用 Skill 工具调用 weather-svg-creator 技能：
- skill: weather-svg-creator

...
```

该命令编排整个工作流：询问用户的温度单位偏好，通过 Agent 工具调用 `weather-agent`，然后通过 Skill 工具调用 `weather-svg-creator` 技能。

---

## ![如何使用](../!/tags/how-to-use.svg)

```bash
$ claude
> /weather-orchestrator
```

---

## ![如何实现](../!/tags/how-to-implement.svg)

让 Claude 为你创建一个 —— 它将在 `.claude/commands/<name>.md` 中生成带有 YAML frontmatter 和正文的 markdown 文件。

---

<a href="https://github.com/shanraisshan/claude-code-best-practice#orchestration-workflow"><img src="../!/tags/orchestration-workflow-hd.svg" alt="编排工作流"></a>

天气编排器是 **命令 → 智能体 → 技能** 编排模式中的 **命令**。它作为入口点 —— 处理用户交互（温度单位偏好），将数据获取委托给 `weather-agent`，并调用 `weather-svg-creator` 技能生成可视化输出。

<p align="center">
  <img src="../orchestration-workflow/orchestration-workflow.svg" alt="命令技能智能体架构流程" width="100%">
</p>

| 组件 | 角色 | 本仓库实现 |
|------|------|------------|
| **命令 (Command)** | 入口点，用户交互 | [`/weather-orchestrator`](../.claude/commands/weather-orchestrator.md) |
| **智能体 (Agent)** | 使用预加载技能（智能体技能）获取数据 | [`weather-agent`](../.claude/agents/weather-agent.md) 配合 [`weather-fetcher`](../.claude/skills/weather-fetcher/SKILL.md) |
| **技能 (Skill)** | 独立创建输出（技能） | [`weather-svg-creator`](../.claude/skills/weather-svg-creator/SKILL.md) |
