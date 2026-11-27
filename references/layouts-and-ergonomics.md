# Layouts & Ergonomics — 双侧栏、悬停即看、内嵌设置组与折叠面板

本文档定义 **Graphite Console UI** 的窗口结构、二次侧栏选型矩阵、悬停即看预览引擎、Apple 系统设置内嵌容器、`.sg-disclosure` 折叠规范与对称网格布局。

---

## 1. 一级侧栏与窗口外壳（`248px` ↔ `64px`）

- **结构顺序**：`.profile-card`（36px 圆形头像 + 名称 + 版本/模式副标题）→ `.search-box`（`⌘K` Spotlight 跳查）→ `.nav-group-label` + 单色 `.nav-item`（无彩色渐变图标底框，中性 `#282828` / `#e8e8e8` 激活底，仅报警角标用 `--err`）→ `.sidebar-foot`（状态绿/琥珀/红点 + 在线摘要）。
- **折叠态**：通过 `html[data-sidebar-collapsed="true"]` 切换为 `64px` 图标轨，保留 `.profile-avatar` 与 `.nav-icon-badge`，隐藏文字与搜索框。
- **粘性磨砂顶栏（`52px`）**：`background: color-mix(in srgb, var(--bg-canvas) 82%, transparent)` + `backdrop-filter: saturate(180%) blur(20px)`，容纳折叠按钮、视图标题、密度/性能开关、Theme 胶囊与全局操作按钮。

---

## 2. 导航层级选型矩阵（消除翻页与堆叠）

| 场景特征 | 推荐结构 | 反面做法（禁止） |
| :--- | :--- | :--- |
| 顶级功能域（4–9 个） | 左侧一级 `.sidebar` 分组导航 | 顶部塞满超长横向 Tab 栏 |
| 单域内 2–4 个子视图 | 顶部 Apple 分段条 `.subtabs` | 在卡片内部套多级手风琴 |
| 单域内 5+ 子模块 / 配置分类 | **二次侧栏**（`220px` 粘性子导航轨） | 上下滚 3000px 找参数 |
| 列表-详情 / 审阅台 / 日志流 | **Master-Detail `.split-pane`**（`300–316px` 粘性列表 + 右侧详情） | 弹窗 Modal 查看详情或挤成一排 6 个下拉框 |

---

## 3. Master-Detail 分栏与悬停即看预览（Hover-Intent + `Map` Cache）

### 3.1 布局骨架（两层紧凑筛选，告别横向下拉堆砌）

```css
.split-pane {
  display: grid;
  grid-template-columns: 316px minmax(0, 1fr);
  gap: 16px;
  align-items: start;
}
.master-list {
  background: var(--bg-surface);
  border-radius: var(--radius-group);
  box-shadow: var(--shadow-group);
  padding: 13px;
  display: flex;
  flex-direction: column;
  gap: 10px;
  position: sticky;
  top: 66px;
  max-height: calc(100vh - 86px);
  min-width: 0;
}
.master-items {
  display: flex;
  flex-direction: column;
  gap: 3px;
  overflow-y: auto;
  max-height: calc(100vh - 290px);
  padding-right: 2px;
}
.master-item {
  width: 100%;
  display: flex;
  flex-direction: column;
  gap: 2px;
  padding: 8px 10px;
  border: 0;
  border-radius: 10px;
  background: transparent;
  color: inherit;
  font: inherit;
  text-align: left;
  cursor: pointer;
  transition: background-color 120ms var(--ease-out), box-shadow 120ms var(--ease-out);
}
.master-item.active {
  background: var(--bg-active-row);
  box-shadow: inset 0 0 0 1px var(--border-separator);
}
```

### 3.2 悬停即看预览引擎（`bindHoverPreview`）

- 仅在桌面精细指针设备 `@media (hover: hover) and (pointer: fine)` 启用，避免触屏误触。
- `90ms` 防抖定时器 + `mouseleave` 取消，防止快速划过列表时闪烁。
- 若焦点位于 `<input>` / `<textarea>` 内或当前存在未保存修改（`isDirty()`），自动跳过悬停切换以防丢失编辑状态。
- 搭配带容量上限的 `Map` 缓存详情数据，二次掠过零延迟呈现。

```js
function bindHoverPreview(listEl, options) {
  if (!listEl || !window.matchMedia || !window.matchMedia('(hover: hover) and (pointer: fine)').matches) return;
  var opts = options || {};
  var delay = Number(opts.delayMs) || 90;
  var selector = opts.itemSelector || '.master-item';
  var timer = 0;

  listEl.addEventListener('mouseover', function (ev) {
    var item = ev.target && ev.target.closest ? ev.target.closest(selector) : null;
    if (!item || !listEl.contains(item)) return;
    if (typeof opts.isBlocked === 'function' && opts.isBlocked()) return;
    var activeTag = document.activeElement && document.activeElement.tagName;
    if (activeTag === 'INPUT' || activeTag === 'TEXTAREA') return;

    var key = item.dataset.key;
    if (!key || item.classList.contains('active')) return;
    clearTimeout(timer);
    timer = setTimeout(function () {
      if (typeof opts.onPreview === 'function') opts.onPreview(key, item);
    }, delay);
  });

  listEl.addEventListener('mouseleave', function () {
    clearTimeout(timer);
  });
}
```

---

## 4. Apple 系统设置分组内嵌行（Grouped Inset Rows）

```css
.settings-section { margin-bottom: 18px; }
.settings-section-label {
  font-size: 12px;
  font-weight: 600;
  color: var(--text-secondary);
  padding: 0 6px 6px;
  display: flex;
  align-items: center;
  justify-content: space-between;
}
.settings-group, .card {
  background: var(--bg-surface);
  border-radius: var(--radius-group);
  box-shadow: var(--shadow-group);
  padding: 16px 18px;
  min-width: 0;
}
.settings-group.flush { padding: 0; overflow: hidden; }
.settings-row,
.settings-group.flush > .switch-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  min-height: 46px;
  padding: 10px 16px;
  border: 0;
  border-radius: 0;
  background: transparent;
  position: relative;
}
.settings-row + .settings-row::before,
.settings-group.flush > .switch-row + .switch-row::before,
.settings-group.flush > .switch-row + .settings-row::before,
.settings-group.flush > .settings-row + .switch-row::before {
  content: "";
  position: absolute;
  top: 0;
  left: 16px;
  right: 16px;
  height: 1px;
  background: var(--border-separator);
}
.settings-row-info { min-width: 0; flex: 1; }
.settings-row-title { display: block; font-size: 13.5px; font-weight: 500; color: var(--text-primary); }
.settings-desc { display: block; font-size: 11.5px; color: var(--text-muted); margin-top: 2px; line-height: 1.4; }
.settings-row-control { flex-shrink: 0; display: flex; align-items: center; gap: 8px; max-width: 55%; }
```

---

## 5. 统一圆角折叠面板（`details.sg-disclosure`）

用统一 `details.sg-disclosure` 替代一切生硬方框 `<fieldset>` 与默认三角 `<details>`。

```html
<details class="sg-disclosure">
  <summary>
    <span>高级熔断与退避参数</span>
    <span class="disc-chevron-wrap" aria-hidden="true">
      <svg class="disc-chevron" width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><path d="m9 18 6-6-6-6"/></svg>
    </span>
  </summary>
  <div class="sg-disclosure-body">
    <!-- 内部可直接放置 .settings-group.flush 或表单网格 -->
  </div>
</details>
```

```css
details.sg-disclosure {
  background: var(--bg-surface);
  border-radius: var(--radius-group);
  box-shadow: var(--shadow-group);
  overflow: hidden;
}
details.sg-disclosure.nested {
  background: var(--bg-surface-secondary);
  border-radius: var(--radius);
  box-shadow: inset 0 0 0 1px var(--border-subtle);
}
details.sg-disclosure.compact {
  background: var(--bg-surface-secondary);
  border-radius: 11px;
  box-shadow: inset 0 0 0 1px var(--border-subtle);
}
details.sg-disclosure > summary {
  list-style: none;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 10px;
  padding: 13px 16px;
  font-size: 13.5px;
  font-weight: 600;
  cursor: pointer;
  user-select: none;
}
details.sg-disclosure > summary::-webkit-details-marker { display: none; }
.disc-chevron-wrap {
  width: 22px;
  height: 22px;
  border-radius: 999px;
  background: var(--bg-surface-secondary);
  border: 1px solid var(--border-subtle);
  display: inline-flex;
  align-items: center;
  justify-content: center;
  color: var(--text-muted);
  flex-shrink: 0;
}
details.sg-disclosure.nested .disc-chevron-wrap,
details.sg-disclosure.compact .disc-chevron-wrap { background: var(--bg-surface); }
details.sg-disclosure > summary .disc-chevron { transition: transform 280ms var(--ease-spring); }
details.sg-disclosure[open] > summary .disc-chevron { transform: rotate(90deg); }
details.sg-disclosure[open] > summary { border-bottom: 1px solid var(--border-separator); }
.sg-disclosure-body { padding: 14px 16px; }
```

---

## 6. 严格等高对称网格与悬浮脏状态栏

```css
/* 同排模块强制等高对称 */
.kpi-row {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 12px;
  align-items: stretch;
  margin-bottom: 14px;
}
.grid-2-sym { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 12px; align-items: stretch; }
.grid-3-sym { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 12px; align-items: stretch; }
.kpi,
.grid-2-sym > *,
.grid-3-sym > *,
.mode-grid > .mode-card {
  display: flex;
  flex-direction: column;
  height: 100%;
  min-width: 0;
}

/* 底部悬浮未保存修改胶囊 */
.unsaved-bar {
  position: fixed;
  bottom: 18px;
  left: 50%;
  transform: translateX(-50%);
  z-index: 60;
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 8px 14px;
  border-radius: 999px;
  background: color-mix(in srgb, var(--bg-surface) 88%, transparent);
  box-shadow: var(--shadow-popover);
  font-size: 12.5px;
  backdrop-filter: saturate(180%) blur(18px);
  -webkit-backdrop-filter: saturate(180%) blur(18px);
}
```
