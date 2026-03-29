---
name: presentation-structure
description: 关于演示文稿幻灯片格式、权重系统、导航和章节结构的知识
---

# 演示文稿结构技能

关于 `presentation/index.html` 演示文稿结构的知识。

## 文件位置

`presentation/index.html` — 一个包含内联 CSS 和 JS 的单文件 HTML 演示文稿。

## 幻灯片格式

每张幻灯片是一个带有 `data-slide`（顺序编号）和可选 `data-level`（过渡点的旅程等级）属性的 div：

```html
<!-- 普通幻灯片 — 继承上一个 data-level 幻灯片的等级 -->
<div class="slide" data-slide="12">
    <h1>幻灯片标题</h1>
    <!-- 内容 -->
</div>

<!-- 等级过渡幻灯片 — 为此幻灯片及之后的所有幻灯片设置新等级 -->
<div class="slide section-slide" data-slide="10" data-level="low">
    <h1>章节名称</h1>
    <p class="section-desc">等级：低 — 此章节的描述</p>
</div>

<!-- 标题幻灯片（居中） -->
<div class="slide title-slide" data-slide="1">
    <h1>演示文稿标题</h1>
    <p class="subtitle">副标题文本</p>
</div>
```

## 旅程条等级系统

演示文稿使用 4 级系统，而非累积百分比：

- 等级通过关键过渡幻灯片（章节分隔符）上的 `data-level` 属性设置
- `data-level` 幻灯片之后的所有幻灯片继承该等级，直到下一个过渡点
- 旅程条分别填充至 25% / 50% / 75% / 100%，对应低 / 中 / 高 / 专业
- 旅程条在第 1 张幻灯片（标题幻灯片）隐藏；从第 2 张幻灯片开始显示
- 第一个 `data-level` 之前的幻灯片（第 2-9 张）显示空白条（尚未设置等级）
- `.level-badge` 由 JS 自动注入到带有 `data-level` 的幻灯片的 `<h1>` 上 — 请勿在 HTML 中硬编码

### 各章节等级过渡

| 章节 | 幻灯片范围 | data-level | 条高度 |
|------|------------|------------|--------|
| 第 0 部分：简介 | 第 1-4 张 | (无) | 隐藏 / 空白 |
| 第 1 部分：先决条件 | 第 5-9 张 | (无) | 空白 |
| 第 2 部分：更好的提示 | 第 10-17 张 | `low` | 25% |
| 第 3 部分：项目记忆 | 第 18-24 张 | `medium` | 50% |
| 第 4 部分：结构化工作流 | 第 25-28 张 | (继承中) | 50% |
| 第 5 部分：领域知识 | 第 29-33 张 | `high` | 75% |
| 第 6 部分：智能体工程 | 第 34-46 张 | `high` | 75% |
| 附录 | 第 47+ 张 | (继承高) | 75% |

## 导航系统

- `goToSlide(n)` — 用于目录链接，必须匹配实际的 `data-slide` 编号
- `totalSlides` 从 DOM 自动计算（`document.querySelectorAll('[data-slide]').length`）
- 方向键、空格键和触摸滑动用于导航
- 幻灯片计数器在左下角显示 `当前 / 总数`

## 重新编号规则

在添加、删除或重新排序幻灯片后：
1. 从 1 开始按顺序重新编号所有 `data-slide` 属性
2. 更新目录/旅程地图幻灯片中的所有 `goToSlide()` 调用
3. JS 的 `totalSlides` 会自动计算 — 无需手动更新
4. 验证不存在缺口或重复

## 章节分隔符格式

章节分隔符使用 `section-slide` 类。等级过渡章节分隔符带有 `data-level` 属性，并在描述中显示等级名称：

```html
<div class="slide section-slide" data-slide="10" data-level="low">
    <p class="section-number">第 2 部分</p>
    <h1>更好的提示</h1>
    <p class="section-desc">等级：低 — 有效提示以获得真实结果。</p>
</div>
```

JS 会在运行时将 `.level-badge`（如 "→ 低"）注入到等级过渡时的 `<h1>` 中 — 请勿在 HTML 中手动添加。
