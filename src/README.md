# `.form-switch` 切换开关组件使用文档

## 概述

`.form-switch` 是一个纯 CSS 实现的切换开关（Toggle Switch）组件，无需引入任何 JavaScript 库。它基于原生 `<input type="checkbox">` 元素，通过 CSS 伪元素和伪类实现视觉效果，同时保留原生 checkbox 的所有语义特性和可访问性。

---

## 快速开始

### HTML 结构

```html
<label class="form-switch">
  <input type="checkbox" />
</label>
```

只需将一个 `<input type="checkbox">` 包裹在带有 `.form-switch` 类的 `<label>` 中即可。点击整个开关区域（包括轨道和滑块）都会触发状态切换，这得益于 `<label>` 与 `<input>` 的隐式关联。

### 引入样式

```html
<link rel="stylesheet" href="form-switch.css" />
```

---

## 实现原理

### 1. 隐藏原生 Checkbox

原生浏览器 checkbox 外观与自定义开关差异很大，因此需要将其隐藏。组件使用 `appearance: none` 属性来移除浏览器对 checkbox 的默认渲染：

```css
.form-switch input[type="checkbox"] {
  appearance: none;
  -webkit-appearance: none;
  -moz-appearance: none;
  width: 100%;
  height: 100%;
  margin: 0;
  padding: 0;
  border: none;
  border-radius: 13px;
  background-color: #ccc;
  cursor: pointer;
  position: relative;
  transition: background-color 0.25s ease;
}
```

**关键点说明：**

| 属性 | 作用 |
|------|------|
| `appearance: none` | 移除浏览器原生 checkbox 外观，使元素变成一个"空白画布" |
| `width` / `height` | 设置轨道尺寸（48px × 26px），由父容器 `.form-switch` 控制 |
| `border-radius: 13px` | 高度的一半（26 / 2 = 13），形成胶囊形轨道 |
| `background-color: #ccc` | 未选中状态下的轨道底色（灰色） |
| `position: relative` | 为绝对定位的伪元素提供定位上下文 |
| `transition` | 为后续的颜色切换添加平滑过渡动画 |

> **注意：** `appearance: none` 只是移除了视觉外观，checkbox 的可访问性（键盘操作、表单提交、屏幕阅读器识别）完全保留。这是相比 `display: none` 或 `opacity: 0` 方案的核心优势——元素仍然存在于可访问性树中，用户可以按 Space 键切换状态。

---

### 2. 伪元素滑块实现

滑块圆点通过 `::before` 伪元素绘制，无需在 HTML 中添加任何额外标签：

```css
.form-switch input[type="checkbox"]::before {
  content: "";
  position: absolute;
  top: 2px;
  left: 2px;
  width: 22px;
  height: 22px;
  border-radius: 50%;
  background-color: #fff;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.25);
  transition: transform 0.25s ease;
}
```

**设计思路：**

```
┌──────────────────────────────────────┐
│  .form-switch（48 × 26）              │
│  ┌────────────────────────────────┐  │
│  │  input[type="checkbox"]（轨道）  │  │
│  │                                │  │
│  │   ┌──────┐                     │  │
│  │   │ ::b  │  ← 滑块 22×22       │  │
│  │   │efore │     top:2  left:2   │  │
│  │   └──────┘                     │  │
│  │                                │  │
│  └────────────────────────────────┘  │
└──────────────────────────────────────┘
```

- **`content: ""`**：伪元素必须声明 `content` 属性才能渲染，空字符串表示不显示文本内容。
- **`position: absolute`**：相对于设置了 `position: relative` 的 `input` 元素进行定位。
- **`top: 2px; left: 2px`**：在轨道内部留出 2px 的内边距，使圆点不紧贴轨道边缘。
- **`width: 22px; height: 22px`**：圆点直径为 22px，加上上下各 2px 间距，恰好等于轨道高度 26px。
- **`border-radius: 50%`**：将方形元素裁剪为圆形。
- **`box-shadow`**：添加轻微投影，增强立体感。
- **`transition: transform 0.25s ease`**：为后续的位移动画设置过渡效果。

---

### 3. Checked 状态颜色变化

当 checkbox 处于选中状态时，通过 `:checked` 伪类改变轨道背景和滑块位置：

```css
/* 轨道背景色变为绿色 */
.form-switch input[type="checkbox"]:checked {
  background-color: #22c55e;
}

/* 滑块向右平移 */
.form-switch input[type="checkbox"]:checked::before {
  transform: translateX(22px);
}
```

**状态切换效果：**

```
关闭状态（unchecked）：
┌────────────────────────┐
│  ○─────────────────────│   轨道：#ccc（灰色）
└────────────────────────┘   滑块：左侧（left: 2px）

开启状态（checked）：
┌────────────────────────┐
│──────────────────────○ │   轨道：#22c55e（绿色）
└────────────────────────┘   滑块：右侧（translateX: 22px）
```

**位移计算：**

滑块需要移动的距离 = 轨道宽度 - 滑块宽度 - 左侧内边距 - 右侧内边距

```
位移 = 48px - 22px - 2px - 2px = 22px
```

因此 `translateX(22px)` 使滑块恰好到达轨道右端，与左侧保持对称的 2px 间距。

**过渡动画：** 由于轨道的 `background-color` 和滑块的 `transform` 都设置了 `transition`，状态切换时会产生平滑的颜色渐变和位移动画，而非突变。

---

## 完整 API

### CSS 类

| 类名 | 用途 |
|------|------|
| `.form-switch` | 开关容器，应用于 `<label>` 元素 |

### HTML 属性

所有标准 `<input type="checkbox">` 属性均可使用：

| 属性 | 说明 |
|------|------|
| `checked` | 默认选中状态 |
| `disabled` | 禁用开关，阻止用户交互 |
| `name` | 表单提交时的字段名 |
| `value` | 表单提交时的字段值 |
| `id` | 元素唯一标识，可用于显式 `<label for="">` 关联 |

### 状态样式

| 伪类 | 样式效果 |
|------|----------|
| `:checked` | 轨道变绿，滑块移至右侧 |
| `:disabled` | 整体透明度降低至 0.5，鼠标变为禁止图标 |
| `:focus-visible` | 显示绿色外发光环，用于键盘导航时的焦点指示 |

---

## 使用示例

### 基础用法

```html
<label class="form-switch">
  <input type="checkbox" />
</label>
```

### 默认开启

```html
<label class="form-switch">
  <input type="checkbox" checked />
</label>
```

### 禁用状态

```html
<label class="form-switch">
  <input type="checkbox" disabled />
</label>

<label class="form-switch">
  <input type="checkbox" checked disabled />
</label>
```

### 配合文本标签

```html
<div style="display: flex; align-items: center; gap: 8px;">
  <label class="form-switch">
    <input type="checkbox" id="notify" />
  </label>
  <label for="notify">启用通知</label>
</div>
```

### JavaScript 事件监听

```javascript
const toggle = document.querySelector('.form-switch input');

toggle.addEventListener('change', function () {
  console.log('开关状态：', this.checked ? '开启' : '关闭');
});
```

### 表单提交

```html
<form action="/api/settings" method="POST">
  <label class="form-switch">
    <input type="checkbox" name="darkMode" value="on" />
  </label>
  <span>深色模式</span>

  <button type="submit">保存</button>
</form>
```

提交时，若开关处于选中状态，表单数据中会包含 `darkMode=on`；若未选中，则不包含该字段（这是原生 checkbox 的标准行为）。

---

## 自定义主题

可通过覆盖 CSS 变量或直接修改样式来定制开关外观：

```css
/* 修改选中时的轨道颜色 */
.form-switch input[type="checkbox"]:checked {
  background-color: #3b82f6; /* 蓝色 */
}

/* 修改焦点环颜色 */
.form-switch input[type="checkbox"]:focus-visible {
  box-shadow: 0 0 0 3px rgba(59, 130, 246, 0.4);
}

/* 修改滑块颜色 */
.form-switch input[type="checkbox"]::before {
  background-color: #f0f0f0;
}
```

---

## 浏览器兼容性

| 浏览器 | 支持情况 |
|--------|----------|
| Chrome / Edge | 完全支持 |
| Firefox | 完全支持 |
| Safari | 支持 |
| IE 11 | 不支持（`appearance: none` 不生效） |

该组件依赖 `appearance: none`、`::before` 伪元素和 `:checked` 伪类，均为现代浏览器广泛支持的特性。
