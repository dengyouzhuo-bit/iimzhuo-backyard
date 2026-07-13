---
title: "⚛️ React Hooks 深入理解"
date: 2026-07-10
tags: [React, 前端]
---

React Hooks 从 16.8 版本引入以来，已经成为 React 开发的核心范式。这篇文章不罗列 API，而是聚焦三个常用 Hook 的**原理理解和常见误区**。

## useState：状态更新的异步性

`useState` 的状态更新是**异步批处理**的。在同一事件处理函数中多次调用 `setState`，React 会批量合并，只在一次渲染中生效。

```javascript
function Counter() {
  const [count, setCount] = useState(0);

  function handleClick() {
    setCount(count + 1); // count 是闭包中的旧值
    setCount(count + 1); // 同上，不是 +2
    console.log(count);  // 还是旧值
  }
}
```

**解决方案**：使用函数式更新获取最新状态值。

```javascript
setCount(function(prev) { return prev + 1; });
setCount(function(prev) { return prev + 1; }); // 这次正确 +2
```

## useEffect：清理与依赖

`useEffect` 的清理函数不仅会在组件卸载时执行，**每次依赖变化重新执行 effect 之前也会执行**。

```javascript
useEffect(function() {
  var timer = setInterval(function() {
    console.log('tick');
  }, 1000);

  return function() {
    clearInterval(timer); // 依赖变化时会先清理上一个 timer
  };
}, [dep]);
```

**常见误区**：忽略依赖数组导致闭包陷阱，或者把每次渲染都变化的对象/函数放进依赖导致死循环。

## useMemo 和 useCallback

`useMemo` 缓存计算结果，`useCallback` 缓存函数引用。它们是**性能优化工具**，不是语义保证。

```javascript
// useMemo：缓存昂贵的计算结果
var sortedList = useMemo(function() {
  return list.sort(function(a, b) { return a.id - b.id; });
}, [list]);

// useCallback：稳定子组件的函数引用，配合 React.memo
var handleDelete = useCallback(function(id) {
  setItems(function(prev) { return prev.filter(function(item) {
    return item.id !== id;
  }); });
}, []);
```

**注意**：不要在所有地方都加 `useMemo`/`useCallback`，只在真正存在性能问题时才使用。React 的默认行为已经足够快。

## 自定义 Hook：复用逻辑

自定义 Hook 的核心思想是**将组件逻辑提取为可复用的函数**，典型例子如 `useWindowSize`、`useLocalStorage`、`useDebounce`。

```javascript
function useDebounce(value, delay) {
  var [debounced, setDebounced] = useState(value);

  useEffect(function() {
    var timer = setTimeout(function() {
      setDebounced(value);
    }, delay);
    return function() { clearTimeout(timer); };
  }, [value, delay]);

  return debounced;
}
```

{% blockquote %}
Hooks 不是魔法，理解其运行机制才能写出可靠的代码 ✨
{% endblockquote %}
