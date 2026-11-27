# Tokens & Surfaces — 色彩令牌、无泛光表面与主题控制器

本文档提供 **Graphite Console UI** 的完整双主题 CSS 变量、无闪烁初始化引导脚本、字体对比度规范及 `ThemePerfController` 实现。

---

## 1. 双主题 CSS 变量系统（Light / Dark · 严格 `R = G = B`）

```css
:root {
  color-scheme: light;

  /* ── Light Mode: 纯中性纸白与银灰（R = G = B） ── */
  --bg-canvas: #f9f9f9;
  --bg-sidebar: #f2f2f2;
  --bg-surface: #ffffff;
  --bg-surface-secondary: #f4f4f4;
  --bg-sunken: #ececec;
  --bg-control: #ffffff;
  --bg-hover: rgba(0, 0, 0, 0.045);
  --bg-active-row: #e8e8e8;

  /* 文字阶梯 */
  --text-primary: #171717;
  --text-secondary: #525252;
  --text-muted: #808080;
  --text-faint: #a8a8a8;

  /* 边框与内嵌分割线 */
  --border-subtle: rgba(0, 0, 0, 0.07);
  --border-separator: rgba(0, 0, 0, 0.095);
  --border-strong: rgba(0, 0, 0, 0.18);

  /* 单色高反差主按钮 */
  --cta-bg: #171717;
  --cta-bg-hover: #2c2c2c;
  --cta-fg: #ffffff;

  /* 克制微点缀（仅用于焦点环、选中勾、深色开态开关） */
  --brand: #3b7be6;
  --brand-hover: #2d6ad4;
  --brand-soft: rgba(59, 123, 230, 0.10);
  --brand-border: rgba(59, 123, 230, 0.28);
  --accent-text: var(--brand);

  /* 语义状态色 */
  --ok: #15803d;
  --ok-soft: rgba(22, 163, 74, 0.10);
  --ok-border: rgba(22, 163, 74, 0.26);
  --warn: #b45309;
  --warn-soft: rgba(217, 119, 6, 0.11);
  --warn-border: rgba(217, 119, 6, 0.28);
  --err: #be123c;
  --err-soft: rgba(220, 38, 38, 0.09);
  --err-border: rgba(220, 38, 38, 0.26);
  --info: #0284c7;
  --info-soft: rgba(2, 132, 199, 0.10);
  --info-border: rgba(2, 132, 199, 0.28);

  /* 无泛光柔和投影 */
  --shadow-group: 0 0 0 1px var(--border-subtle), 0 1px 2px rgba(0, 0, 0, 0.03);
  --shadow-tile: 0 0 0 1px var(--border-subtle), 0 2px 6px rgba(0, 0, 0, 0.035);
  --shadow-popover: 0 12px 32px rgba(0, 0, 0, 0.12), 0 0 0 1px var(--border-subtle);
  --shadow-seg: 0 1px 2px rgba(0, 0, 0, 0.07), 0 0 0 0.5px rgba(0, 0, 0, 0.05);

  /* Snow-Glass 开关轨道 */
  --sg-track-off: rgba(0, 0, 0, 0.10);
  --sg-track-on-start: #222222;
  --sg-track-on-end: #111111;

  /* 圆角、布局、字体与物理缓动 */
  --radius-sm: 8px;
  --radius: 12px;
  --radius-group: 16px;
  --radius-tile: 16px;
  --sidebar-w: 248px;
  --font-sans: -apple-system, BlinkMacSystemFont, "SF Pro Text", "SF Pro Display", "PingFang SC", "Hiragino Sans GB", "Microsoft YaHei UI", sans-serif;
  --font-mono: ui-monospace, "SF Mono", "JetBrains Mono", Consolas, monospace;

  --ease-out: cubic-bezier(0.16, 1, 0.3, 1);
  --ease-spring: cubic-bezier(0.22, 1.35, 0.3, 1);
  --ease-drawer: cubic-bezier(0.32, 0.72, 0, 1);
}

html[data-theme="dark"] {
  color-scheme: dark;

  /* ── Dark Mode: Graphite 纯正石墨炭黑（R = G = B，零蓝紫偏色） ── */
  --bg-canvas: #181818;
  --bg-sidebar: #161616;
  --bg-surface: #222222;
  --bg-surface-secondary: #282828;
  --bg-sunken: #1c1c1c;
  --bg-control: #2e2e2e;
  --bg-hover: rgba(255, 255, 255, 0.06);
  --bg-active-row: #282828;

  --text-primary: #ececec;
  --text-secondary: #b0b0b0;
  --text-muted: #7e7e7e;
  --text-faint: #555555;

  --border-subtle: rgba(255, 255, 255, 0.075);
  --border-separator: rgba(255, 255, 255, 0.095);
  --border-strong: rgba(255, 255, 255, 0.18);

  --cta-bg: #ececec;
  --cta-bg-hover: #ffffff;
  --cta-fg: #141414;

  --brand: #5b8fe8;
  --brand-hover: #70a0f2;
  --brand-soft: rgba(91, 143, 232, 0.16);
  --brand-border: rgba(91, 143, 232, 0.34);
  --accent-text: #7aa8f5;

  --ok: #4ade80;
  --ok-soft: rgba(74, 222, 128, 0.12);
  --ok-border: rgba(74, 222, 128, 0.28);
  --warn: #e59350;
  --warn-soft: rgba(229, 147, 80, 0.14);
  --warn-border: rgba(229, 147, 80, 0.32);
  --err: #f87171;
  --err-soft: rgba(248, 113, 113, 0.14);
  --err-border: rgba(248, 113, 113, 0.32);
  --info: #60a5fa;
  --info-soft: rgba(96, 165, 250, 0.14);
  --info-border: rgba(96, 165, 250, 0.32);

  /* 深色严禁白色顶边 inset 0 1px 0 泛光，改用极微轮廓 + 深色落地阴影 */
  --shadow-group: 0 0 0 1px var(--border-subtle), 0 2px 10px rgba(0, 0, 0, 0.28);
  --shadow-tile: 0 0 0 1px var(--border-subtle), 0 3px 12px rgba(0, 0, 0, 0.32);
  --shadow-popover: 0 16px 40px rgba(0, 0, 0, 0.62), 0 0 0 1px rgba(255, 255, 255, 0.10);
  --shadow-seg: 0 1px 2px rgba(0, 0, 0, 0.45), 0 0 0 0.5px rgba(255, 255, 255, 0.08);

  --sg-track-off: #343434;
  --sg-track-on-start: #5b8fe8;
  --sg-track-on-end: #4b7fd6;
}

/* 主题切换 420ms 同步淡入淡出（高性能模式下跳过） */
html.theme-changing:not([data-perf="performance"]) *,
html.theme-changing:not([data-perf="performance"]) *::before,
html.theme-changing:not([data-perf="performance"]) *::after {
  transition:
    background-color 420ms ease,
    border-color 420ms ease,
    color 420ms ease,
    box-shadow 420ms ease !important;
}

/* 性能模式降级：立即取消毛玻璃合成，适合低配核显或高频日志刷新 */
html[data-perf="performance"] .sidebar,
html[data-perf="performance"] .topbar,
html[data-perf="performance"] .unsaved-bar,
html[data-perf="performance"] .sg-select-menu,
html[data-perf="performance"] .ui-glass {
  backdrop-filter: none !important;
  -webkit-backdrop-filter: none !important;
  animation: none !important;
}
```

---

## 2. 排版与高对比度原则 · Typography & Readability

```css
*, *::before, *::after { box-sizing: border-box; }
html, body {
  margin: 0;
  padding: 0;
  height: 100%;
  background: var(--bg-canvas);
  color: var(--text-primary);
  font-family: var(--font-sans);
  font-size: 13.5px;
  line-height: 1.5;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}
.mono, code, pre { font-family: var(--font-mono); }
.ui-num, .kpi-val, .nav-badge, td.num, th.num { font-variant-numeric: tabular-nums; }
```

| 文本类型 | 推荐字号 / 字重 | 颜色令牌 | 禁区说明 |
| :--- | :--- | :--- | :--- |
| 页面大标题 `.view-header h1` | `22px` / `700` / `-0.025em` | `--text-primary` | 保持克制，不使用超大落地页字号 |
| 卡片 / 区块标题 | `14.5px` / `650` | `--text-primary` | 不可与行标题同级混用 |
| 行标题 / 开关标题 / 表格正文 | `13.5px` / `500` | `--text-primary` | — |
| **实际阅读正文 / 详情转录 / 卡片内容** | `13px–13.5px` / `400–500` | **`--text-primary`** | **严禁使用 `--text-muted` 渲染需要仔细阅读的内容** |
| 字段标签 / 分组小标题 | `12px` / `600` | `--text-secondary` | — |
| 单行辅助说明 `.settings-desc` | `11.5px` / `400` | `--text-muted` | 仅用于解释性副文本与时间戳 |

---

## 3. 无闪烁引导与 `ThemePerfController`

在 `<head>` 中尽早执行 `applyAttrs()`，确保首帧渲染前即挂载 `data-theme`、`data-density` 与 `data-perf`，彻底消除白屏闪烁。

```js
(function (global) {
  'use strict';
  var KEYS = {
    theme: 'console-ui-theme',
    density: 'console-ui-density',
    perf: 'console-ui-perf'
  };

  function safeGet(key) {
    try { return global.localStorage ? global.localStorage.getItem(key) : null; } catch (_e) { return null; }
  }
  function safeSet(key, val) {
    try { if (global.localStorage) global.localStorage.setItem(key, String(val)); } catch (_e) { /* ignore */ }
  }

  function resolveTheme(explicit) {
    if (explicit === 'dark' || explicit === 'light') return explicit;
    var saved = safeGet(KEYS.theme);
    if (saved === 'dark' || saved === 'light') return saved;
    try {
      return global.matchMedia && global.matchMedia('(prefers-color-scheme: dark)').matches ? 'dark' : 'light';
    } catch (_e) {
      return 'dark';
    }
  }

  function resolveDensity(explicit) {
    if (explicit === 'compact' || explicit === 'comfortable') return explicit;
    return safeGet(KEYS.density) === 'compact' ? 'compact' : 'comfortable';
  }

  function resolvePerf(explicit) {
    if (explicit === 'performance' || explicit === 'balanced') return explicit;
    return safeGet(KEYS.perf) === 'performance' ? 'performance' : 'balanced';
  }

  function applyAttrs(opts) {
    var root = global.document && global.document.documentElement;
    if (!root) return {};
    var state = {
      theme: resolveTheme(opts && opts.theme),
      density: resolveDensity(opts && opts.density),
      perf: resolvePerf(opts && opts.perf)
    };
    root.setAttribute('data-theme', state.theme);
    root.setAttribute('data-density', state.density);
    root.setAttribute('data-perf', state.perf);
    root.style.colorScheme = state.theme;
    return state;
  }

  var fadeTimer = 0;
  function setTheme(next, opts) {
    var val = next === 'dark' ? 'dark' : 'light';
    var root = global.document && global.document.documentElement;
    var perf = resolvePerf();
    var reduced = false;
    try { reduced = global.matchMedia && global.matchMedia('(prefers-reduced-motion: reduce)').matches; } catch (_e) {}
    if (root && (!opts || opts.animate !== false) && perf !== 'performance' && !reduced) {
      root.classList.add('theme-changing');
      clearTimeout(fadeTimer);
      fadeTimer = setTimeout(function () { root.classList.remove('theme-changing'); }, 440);
    }
    safeSet(KEYS.theme, val);
    return applyAttrs({ theme: val });
  }

  function setDensity(next) {
    var val = next === 'compact' ? 'compact' : 'comfortable';
    safeSet(KEYS.density, val);
    return applyAttrs({ density: val });
  }

  function setPerfMode(next) {
    var val = next === 'performance' ? 'performance' : 'balanced';
    safeSet(KEYS.perf, val);
    return applyAttrs({ perf: val });
  }

  applyAttrs();

  global.ConsoleUiKit = Object.assign(global.ConsoleUiKit || {}, {
    applyAttrs: applyAttrs,
    setTheme: setTheme,
    setDensity: setDensity,
    setPerfMode: setPerfMode,
    getState: function () {
      return { theme: resolveTheme(), density: resolveDensity(), perf: resolvePerf() };
    }
  });
})(typeof window !== 'undefined' ? window : globalThis);
```
