---
title: "📝 JavaScript 基础回顾：变量与类型"
date: 2026-07-03
tags: [JavaScript, 前端]
---

最近在重新系统性地复习 JavaScript 基础，发现自己过去对很多细节的理解还不够扎实。这篇文章整理一下变量声明和类型相关的内容。

## 变量声明：var、let、const

### var 的问题

`var` 是 ES5 时代的变量声明方式，有以下几个问题：

- **函数作用域**而非块作用域，容易导致变量泄露
- **变量提升**导致的 `undefined` 问题
- 允许重复声明，容易造成意外覆盖

```javascript
// var 的变量提升
console.log(x); // undefined，而不是 ReferenceError
var x = 5;
```

### let 和 const

ES6 引入了 `let` 和 `const`，解决了上述问题：

- 块级作用域 — `{}` 内声明的变量不会泄漏
- 存在暂时性死区（TDZ），声明前访问会抛出 `ReferenceError`
- `const` 声明常量，但对象属性仍可修改

```javascript
// TDZ 示例
console.log(y); // ReferenceError
let y = 10;

// const 的对象属性可变
const obj = { a: 1 };
obj.a = 2; // OK
obj = {};  // TypeError
```

## JavaScript 的类型系统

JS 有 7 种原始类型和 1 种引用类型：

- 原始类型：`number`、`string`、`boolean`、`undefined`、`null`、`symbol`、`bigint`
- 引用类型：`object`（包括数组、函数、Date 等）

### 常见的类型判断方式

`typeof` 是最常用的方式，但有一些陷阱：

```javascript
typeof null          // "object" — 历史遗留 bug
typeof []            // "object" — 无法区分数组
typeof function(){}  // "function" — 函数是特殊的对象
```

对于数组，推荐使用 `Array.isArray()`；对于更复杂的类型判断，可以使用 `Object.prototype.toString.call()`。

## 类型转换

隐式类型转换是 JS 面试的常见考点：

```javascript
[] + []    // "" — 空字符串
[] + {}    // "[object Object]"
{} + []    // 0 — {} 被解析为空代码块
true + true // 2 — 布尔值转为数字
```

理解 `ToPrimitive`、`valueOf` 和 `toString` 的调用顺序是掌握类型转换的关键。

{% blockquote %}
基础不牢，地动山摇。越是简单的东西越值得反复咀嚼 🌟
{% endblockquote %}
