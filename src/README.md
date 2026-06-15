# `.form-switch` —— 纯 CSS 切换开关组件

一个**不依赖任何 JavaScript** 的切换开关（toggle switch）。底层就是一个原生
`<input type="checkbox">`，加上一个 class 即可渲染成开关样式，天然支持表单提交、
键盘操作（`Tab` 聚焦、`Space` 切换）与无障碍语义。

---

## 引入

```html
<link rel="stylesheet" href="form-switch.css">
```

## 基本用法

给任意复选框加上 `class="form-switch"`：

```html
<input type="checkbox" class="form-switch">
```

配合 `<label>` 让文字也可点击（推荐）：

```html
<label>
  <input type="checkbox" class="form-switch">
  启用桌面通知
</label>
```

---

## 工作原理

整个组件只用到一个 checkbox 元素，三个关键点：

### 1. 隐藏原生 checkbox

通过 `appearance: none` 去掉浏览器为复选框绘制的默认勾选框。元素本身被“清空”后，
就可以把它当作开关的**轨道（track）**来绘制——设置宽高、胶囊圆角和背景色。

```css
.form-switch {
  appearance: none;            /* 抹掉原生勾选框外观 */
  width: 52px;
  height: 32px;
  background-color: #cbd5e1;   /* 关闭状态的轨道颜色 */
  border-radius: 16px;         /* 高度的一半 → 胶囊形 */
}
```

> 这里没有用 `display:none` / `visibility:hidden` 来隐藏 checkbox，而是把它“改造”成轨道本身。
> 这样元素依然能聚焦、可点击、能参与表单提交，无障碍语义也得以保留。

### 2. 用伪元素做滑块

轨道画好后，用 `::before` 伪元素生成会滑动的圆点（knob）。它绝对定位在轨道左侧，
并对 `transform` 加过渡动画，从而获得平滑的滑动效果。

```css
.form-switch {
  position: relative;          /* 给滑块提供定位上下文 */
}

.form-switch::before {
  content: "";
  position: absolute;
  top: 4px;
  left: 4px;
  width: 24px;                 /* = 轨道高 − 上下间距(4+4) */
  height: 24px;
  background-color: #fff;
  border-radius: 50%;          /* 圆形滑块 */
  transition: transform 0.25s ease;
}
```

### 3. checked 状态的颜色变化

利用 `:checked` 伪类，在选中时**切换轨道背景色**，同时用 `translateX` 把滑块平移到右侧。
位移量等于 `轨道宽 − 轨道高`（`52 − 32 = 20px`），刚好让滑块贴住右边缘。

```css
.form-switch:checked {
  background-color: #2563eb;   /* 打开 → 轨道变蓝 */
}

.form-switch:checked::before {
  transform: translateX(20px); /* 打开 → 滑块滑到右侧 */
}
```

颜色与位移都加了 `transition`，因此开/关之间是平滑过渡，而非生硬跳变。

---

## 状态

| 状态 | 写法 | 说明 |
| --- | --- | --- |
| 关闭 | `<input type="checkbox" class="form-switch">` | 默认状态 |
| 开启 | `<input ... class="form-switch" checked>` | 加 `checked` 属性 |
| 禁用 | `<input ... class="form-switch" disabled>` | 半透明 + 禁用光标 |
| 键盘聚焦 | 自动 | `:focus-visible` 显示焦点环；鼠标点击不显示 |

---

## 自定义主题

组件把尺寸与配色都暴露成 CSS 变量，覆盖变量即可换肤，**无需改动组件源码**：

```html
<!-- 改成绿色 -->
<input type="checkbox" class="form-switch" style="--switch-on:#16a34a">

<!-- 加大尺寸 -->
<input type="checkbox" class="form-switch"
       style="--switch-width:72px; --switch-height:40px">
```

也可以在你自己的样式表里批量覆盖：

```css
.form-switch {
  --switch-on: #16a34a;
  --switch-width: 60px;
}
```

### 可用变量

| 变量 | 默认值 | 含义 |
| --- | --- | --- |
| `--switch-width` | `52px` | 轨道宽度 |
| `--switch-height` | `32px` | 轨道高度（同时决定圆角与滑块直径） |
| `--switch-gap` | `4px` | 滑块与轨道边缘的间距 |
| `--switch-off` | `#cbd5e1` | 关闭时的轨道颜色 |
| `--switch-on` | `#2563eb` | 打开时的轨道颜色 |
| `--switch-knob` | `#ffffff` | 滑块颜色 |
| `--switch-speed` | `0.25s` | 动画时长 |

> 滑块的位移量由 `--switch-width` 与 `--switch-height` 自动计算
> （`translateX(width − height)`），因此改尺寸时滑块行程会自动适配，无需手动调整。

---

## 无障碍建议

- 用 `<label>` 包裹开关与说明文字，扩大可点击区域并关联语义。
- 若开关旁没有可见文字，请补充 `aria-label`，例如
  `<input type="checkbox" class="form-switch" aria-label="开启深色模式">`。
- 组件保留了原生 checkbox，因此 `Tab` 聚焦、`Space` 切换、表单提交均开箱即用。

---

## 在线预览

用浏览器直接打开同目录下的 [`index.html`](index.html)，即可看到全部状态与自定义示例的实时效果。
