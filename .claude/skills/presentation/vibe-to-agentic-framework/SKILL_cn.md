---
name: vibe-to-agentic-framework
description: 演示文稿背后的概念框架 —— "Vibe Coding 到 Agentic Engineering" 的含义、旅程结构的由来，以及每张幻灯片如何契合叙事弧线
---

# "Vibe Coding 到 Agentic Engineering" 框架

此技能教授演示文稿背后的**概念模型**。每张幻灯片和每个章节都在讲述一个单一的故事：开发者如何逐步从无结构的"vibe coding"（低级）走向高级的 agentic engineering（高级）。

## 核心概念

**Vibe Coding（低级）** 是指开发者毫无结构地使用 Claude Code —— 没有项目上下文、没有约定、没有可复用的知识。每次提示都是一次抛硬币。Claude 可能创建随机的端点、忽略现有模式、跳过测试，并产生不一致的代码。每次交互都让代码库向熵增方向漂移。

**Agentic Engineering（高级）** 是指 Claude Code 作为一个完全配置好的工程系统运行。它了解项目架构（CLAUDE.md）、遵循范围化的约定（Rules）、按需加载领域专业知识（Skills）、委托给专门的工作者（Agents）、编排多步骤工作流（Commands）、自动化生命周期事件（Hooks），并连接外部工具（MCP Servers）。每次提示都产生一致的、经过测试的、生产级质量的代码。

这两个极端之间的旅程是**渐进式和累积式的**。每个最佳实践都建立在前一个之上，演示文稿按照开发者应该采用的顺序来教授它们。

## 四级旅程系统

演示文稿使用 4 级评分系统而非百分比进度条：

| 级别 | 顺序 | 颜色 | 旅程条高度 | 描述 |
|-------|-------|-------|--------------------|-------------|
| Low | 1 | 红/橙色 (`hsl(0, 70%, 45%)`) | 25% | Vibe coding 领域 —— 无结构 |
| Medium | 2 | 黄色 (`hsl(40, 70%, 45%)`) | 50% | 结构化工作流，部分自动化 |
| High | 3 | 浅绿色 (`hsl(80, 70%, 45%)`) | 75% | 领域知识、技能、自定义代理 |
| Pro | 4 | 深绿色 (`hsl(120, 70%, 45%)`) | 100% | 完整 agentic engineering，多代理团队 |

旅程条在幻灯片 1（标题幻灯片）上隐藏，从幻灯片 2 开始显示。级别通过关键过渡幻灯片上的 `data-level` 属性设置，并由后续幻灯片继承，直到下一次级别变更。当级别变化时，一个 `.level-badge` 由 JS 注入到幻灯片的 `h1` 上（不要在 HTML 中硬编码这些）。

## 贯穿示例：TodoApp Monorepo

每个技术都在一个现实的全栈项目上演示。演示文稿展示了从普通项目（vibe coding）到完整 Claude Code 配置项目（agentic engineering）的转变：

**之前（Vibe Coding）：**
```
todoapp/
├── backend/          # FastAPI (Python)
│   ├── main.py
│   ├── routes/
│   ├── models/
│   └── tests/
└── frontend/         # Next.js (TypeScript)
    ├── components/
    ├── pages/
    └── lib/
```

**之后（Agentic Engineering）：**
```
todoapp/
├── .claude/                  # Claude Code 配置
│   ├── agents/               # 自定义子代理
│   ├── skills/               # 领域知识
│   ├── commands/             # 斜杠命令
│   ├── hooks/                # 生命周期脚本
│   ├── rules/                # 模块化指令
│   ├── settings.json         # 团队设置
│   └── settings.local.json   # 个人设置
├── backend/
│   └── CLAUDE.md             # 后端指令
├── frontend/
│   └── CLAUDE.md             # 前端指令
├── .mcp.json                 # 托管的 MCP 服务器
└── CLAUDE.md                 # 项目指令
```

**为什么选 TodoApp？** 它足够小可以放在幻灯片上，但又足够复杂可以演示真实问题：一个有路由模式和测试约定的后端，一个有组件层次结构和设计令牌的前端，以及一个跨领域关注点（如添加新功能）需要双方协调的 monorepo 结构。

TodoApp 让 vibe-coding 问题变得具体：没有结构，让 Claude"添加笔记功能"会产生一个随机的 `/api/notes` 端点，不遵循 `routes/todos.py` 模式；一个独立的页面，没有侧边栏导航；以及零测试。有了完整的 agentic 配置，同样的请求会产生遵循现有模式的路由、集成到侧边栏的页面，以及匹配 `test_todos.py` 风格的测试。

## 旅程弧线：为什么是这个顺序

演示文稿遵循一个精心设计的教学序列。每个章节解锁一个新的能力层：

### 第 0 部分：介绍（幻灯片 1-4，无权重）
**目的：** 搭建舞台。介绍 TodoApp，定义 vibe coding，展示目的地。
- 标题幻灯片建立旅程隐喻
- Example Project 展示转变：TodoApp 的前后对比 —— 普通项目结构 vs 完整 Claude Code 配置（.claude/、CLAUDE.md、.mcp.json 等）
- "What is Vibe Coding?" 创建 0% 基线 —— 痛点所在
- Journey Map 提供可点击的目录，展示前方的完整路径

### 第 1 部分：前提条件（幻灯片 5-9，无权重）
**目的：** 安装并运行 Claude Code。这纯粹是后勤性的 —— 还没有工程实践。
- 安装、认证、首次会话、界面概览
- 无权重，因为知道如何安装工具不会提高代码质量
- "首次会话"就是 vibe coding —— 这是有意的，让开发者亲身体验 0% 状态

### 第 2 部分：更好的提示（幻灯片 10-17，级别：Low）
**目的：** 第一次真正的改进。更好的输入产生更好的输出，即使没有任何项目配置。
- **好提示 vs 坏提示：** 具体、范围化的提示 vs 模糊的请求。最简单的可能改进。
- **提供上下文：** 使用 `@files` 给 Claude 需要的代码。立即减少幻觉。
- **上下文窗口 & /compact：** 理解有限的上下文窗口可以防止长会话中的响应退化。
- **Plan Mode：** `/plan` 强制先思考后编码。防止在错误方法上浪费精力。

**为什么是 Low 级别：** 提示是基础性的但有限。它改善了单个交互，但不创造持久的项目知识。每次会话都从零开始。

### 第 3 部分：项目记忆（幻灯片 18-24，级别：Medium）
**目的：** 从会话级知识到项目级知识的飞跃。Claude 现在可以跨会话记忆。
- **CLAUDE.md & /init：** 项目的"Claude 的 README"。建立架构、技术栈和约定。这是影响最大的单个文件。
- **包含什么：** 编写有效 CLAUDE.md 内容的实用指南（保持在 150 行以内，专注于 Claude 需要知道的内容）。
- **Rules：** `.claude/rules/` 中路径范围化的约定。Rules 是一个乘数器 —— 它们自动应用于每个匹配文件，无需开发者努力就强制一致性。一个 `backend-testing.md` rule 确保每个测试永远遵循相同模式。

**为什么是 Medium 级别：** 项目记忆将 Claude 从无状态工具转变为有上下文的协作者。但知识本身不创造工作流。

### 第 4 部分：结构化工作流（幻灯片 25-28，级别：Medium）
**目的：** 防止浪费精力并提高执行质量的系统方法。
- **Task Lists：** 将复杂工作分解为可跟踪的步骤。防止范围蔓延并确保完整性。
- **Model Selection：** 选择正确的模型（Opus 用于架构，Sonnet 用于实现，Haiku 用于快速任务）优化成本和质量。

**仍是 Medium 级别：** 工作流很重要，但概念相对简单。它们建立在第 3 部分的项目记忆之上，更系统地使用它。向 High 的跃升来自领域知识。

### 第 5 部分：领域知识（幻灯片 29-33，级别：High）
**目的：** 可复用、按需的专业知识。Skills 是静态记忆（CLAUDE.md/Rules）和动态代理之间的桥梁。
- **什么是 Skills：** Skills 作为打包的领域知识，Claude 在相关时加载。渐进式披露的概念。
- **创建 Skills：** 实操：为 TodoApp 构建 `frontend-conventions` skill，教授 Tailwind 令牌、组件模式和侧边栏集成。
- **Skill Frontmatter & 调用：** 技术细节：YAML frontmatter、手动 vs 自动发现调用、`context: fork` 选项。

**为什么是 High 级别：** Skills 是第一个"乘数器"概念 —— 一个 skill 定义改善其领域内的每个未来交互。但 skills 是被动知识；它们需要代理才能变得主动。

### 第 6 部分：Agentic Engineering（幻灯片 34-46，级别：High）
**目的：** 本演示文稿涵盖的目的地。自主、专门的代理协调工作以端到端构建功能。
- **什么是 Agents：** 具有受限工具和预加载 skills 的专门子代理概念。
- **Frontend Engineer Agent：** 一个具体的代理，使用 TodoApp 的前端约定，将路由添加到侧边栏，遵循设计令牌。前后对比展示转变。
- **Backend Engineer Agent：** 后端的并行代理 —— 遵循 FastAPI 路由模式、SQLAlchemy 模型，编写匹配现有风格的测试。
- **Commands & Orchestration：** 顶峰模式：Command → Agent → Skills。单个 `/add-feature` 命令协调前端 + 后端代理，每个都有自己的 skills，交付完整功能。这是架构巅峰。
- **Hooks & MCP：** 生命周期自动化（pre-commit 检查、声音通知）和外部工具集成。最后的自动化层。
- **Command → Agent → Skills：** 完整架构图。展示所有部分如何连接：命令调用代理，代理加载 skills，skills 提供知识。这是"High 级别"理解幻灯片。

**为什么是 High 级别：** 本节涵盖本演示文稿教授的最高价值实践。之前的一切都是为此铺垫。编排和 agentic 工作流代表了本课程涵盖的天花板 —— 完整的 Pro（多代理团队、高级编排模式）超出了本演示文稿的范围。

### High Level 幻灯片（幻灯片 44）
庆祝时刻。展示完整的 TodoApp 配置：
- CLAUDE.md 用于项目上下文
- Rules 用于路径范围化约定
- Skills 用于领域知识
- Agents 用于一致执行
- Commands 用于编排工作流
- Hooks 用于生命周期自动化
- MCP servers 用于外部工具

### 附录（幻灯片 47+，无权重）
**目的：** 参考材料。每个命令、设置和配置选项。无权重，因为这些是参考查询，不是旅程里程碑。包括：工具使用、所有斜杠命令、commit/PR 工作流、自定义选项、调试技巧和黄金法则。

## 编辑幻灯片时如何使用此框架

创建或修改幻灯片时，请考虑：

1. **这个概念在旅程的哪个位置？** 关于"提示中更好的错误消息"的幻灯片属于第 2 部分（提示，Low 级别）。关于"代理记忆范围"的幻灯片属于第 6 部分（agentic，High 级别）。

2. **前后对比是什么？** 每张重要幻灯片都应该隐式或显式地展示对比：Low 级别（vibe coding）会发生什么 vs 这个技术会发生什么。使用 TodoApp 让它具体化。

3. **级别分配感觉对吗？** 级别过渡发生在 Part 章节边界。章节内的单个幻灯片继承章节的级别。

4. **它是否建立在之前的内容上？** Skills 假设开发者已经知道 CLAUDE.md 和 Rules。Agents 假设他们知道 Skills。Commands 假设他们知道 Agents。永远不要在其章节之前引用一个概念。

5. **使用 TodoApp。** 抽象解释会让观众失去兴趣。展示实际的 `routes/todos.py` 代码、实际的 `Sidebar.tsx` 组件、实际的 `CLAUDE.md` 内容。贯穿示例是让框架变得可触摸的关键。

## 级别过渡参考表

| 幻灯片 | 幻灯片名称 | data-level | 级别标签 |
|-------|-----------|------------|-------------|
| 10 | Better Prompting（章节分隔） | `data-level="low"` | Low |
| 18 | Project Memory（章节分隔） | `data-level="medium"` | Medium |
| 29 | Domain Knowledge（章节分隔） | `data-level="high"` | High |
| 34 | Agentic Engineering（章节分隔） | `data-level="high"` | High |

所有其他幻灯片继承在它们之前设置的最后一个 `data-level` 属性。幻灯片 1-9（Intro + Prerequisites）没有级别，并保持条隐藏，直到幻灯片 2 显示"Low"（幻灯片 2-9 在幻灯片 10 的第一个级别过渡之前，所以条显示为空/零直到幻灯片 10）。

**注意：** 主演示文稿（`presentation/index.html`）上限为 **High** 级别 —— 不使用 `data-level="pro"`。Pro 刻度标记在旅程条上保持可见作为理论天花板，但填充永远不会到达它。视频演示文稿（`1-video-workflow.html`）上限为 **Medium** 级别。
