---
title: "🎨 CSS 布局实战：Flexbox 和 Grid 的对比"
date: 2026-07-05
tags: [CSS, 前端]
---

Flexbox 和 Grid 是现代 CSS 布局的两大核心工具。初学时常困惑"什么时候用 Flex，什么时候用 Grid"，这篇文章通过实际场景对比来梳理选择思路。

## Flexbox：一维布局利器

Flexbox 适合处理**单行或单列**的排列问题。核心概念：主轴（main axis）和交叉轴（cross axis）。

### 典型场景

- 导航栏的水平排列
- 卡片内元素的垂直居中
- 等宽按钮组
- 自动填充剩余空间

```css
/* 经典导航栏 */
.nav {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 16px;
}
```

Flex 的核心属性：`flex-grow`（放大比例）、`flex-shrink`（缩小比例）、`flex-basis`（初始大小），三者可缩写为 `flex: 1 1 auto`。

## Grid：二维布局王牌

Grid 擅长处理**同时有行和列**的复杂布局。可以在父容器上定义网格结构，子元素自动归位。

### 典型场景

- 仪表盘式多卡片网格
- 响应式商品列表（自动适配列数）
- 整页布局（header + sidebar + content + footer）

```css
/* 响应式卡片网格 */
.card-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
  gap: 20px;
}
```

## 选择策略

一个简单的判断方法：

- 只看**一行或一列**的排列 → **Flexbox**
- 需要同时控制**行和列** → **Grid**
- 内容是**内容驱动**（不确定子项数量） → Flexbox
- 布局是**设计驱动**（有明确的网格结构） → Grid

两者也可以混用：外层用 Grid 定义大结构，内层用 Flex 排列细节。

{% blockquote %}
不纠结于"谁更好"，关键是理解各自的适用场景，用对地方 🎯
{% endblockquote %}
