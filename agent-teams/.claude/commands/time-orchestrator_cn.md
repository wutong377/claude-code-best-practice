---
model: haiku
---

# 时间编排器命令

获取迪拜（Asia/Dubai, UTC+4）的当前时间并创建可视化 SVG 时间卡片。

## 工作流程

### 步骤 1：获取迪拜当前时间

使用 Agent 工具调用时间代理：
- subagent_type: time-agent
- description: 获取迪拜当前时间
- prompt: 获取迪拜（Asia/Dubai, UTC+4）的当前时间。精确返回三个字段：`time`（时间部分，例如 "14:30:45"）、`timezone`（"GST (UTC+4)"）和 `formatted`（完整格式化字符串，例如 "2026-03-12 14:30:45 +04"）。该代理有一个预加载的技能（time-fetcher），提供了详细的说明。
- model: haiku

等待代理完成并捕获返回的时间数据。

### 数据契约

time-agent 必须返回这三个字段：
- **time**: 时间部分（例如 "14:30:45"）
- **timezone**: "GST (UTC+4)"
- **formatted**: 完整格式化字符串（例如 "2026-03-12 14:30:45 +04"）

### 步骤 2：创建 SVG 时间卡片

使用 Skill 工具调用 time-svg-creator 技能：
- skill: time-svg-creator
- args: 传递步骤 1 的时间数据 — 包含 `time`、`timezone` 和 `formatted` 值

该技能将使用步骤 1 的时间数据（在当前上下文中可用）来创建 SVG 卡片并写入输出文件。

## 关键要求

1. **使用 Agent 工具调用 time-agent**：不要使用 bash 命令来调用代理。必须使用 Agent 工具并设置 `subagent_type: "time-agent"`。
2. **使用 Skill 工具调用 SVG 创建器**：通过 Skill 工具并设置 `skill: "time-svg-creator"` 来调用 SVG 创建器，而不是使用 Agent 工具。
3. **顺序执行**：代理必须完成并返回时间数据后才能调用技能。不要并行运行它们。
4. **数据传递**：确保在调用技能时，代理响应中的所有三个字段（time、timezone、formatted）都在上下文中可用。

## 输出摘要

两个步骤完成后，向用户提供清晰的摘要，显示：
- 已获取的迪拜当前时间
- 时区：GST (UTC+4)
- 完整格式化的时间戳
- SVG 卡片已创建于 `agent-teams/output/dubai-time.svg`
- 摘要已写入 `agent-teams/output/output.md`
