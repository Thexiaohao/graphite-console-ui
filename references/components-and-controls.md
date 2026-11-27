# Components & Controls — 无原生残影控件与渐进增强组件

本文档包含可直接复制使用的滚动条重置、零特异度表单兜底、Snow-Glass 弹性开关与复选框、双图标主题胶囊、分段选择器、语义筛选胶囊、按钮系统与渐进式浮层 `<select>` Portal。

---

## 1. 无箭头 `7px` 胶囊滚动条（Chromium 关键防坑）

> **关键规则**：在 Chromium 121+（Windows/Linux）中，若无条件声明 `scrollbar-width: thin`，会强制覆盖 `::-webkit-scrollbar*` 并恢复丑陋的 Win32 ▲/▼ 箭头。必须将 `scrollbar-width` 隔离在 `@supports not selector(::-webkit-scrollbar)` 内。

```css
::-webkit-scrollbar {
  width: 7px;
  height: 7px;
}
::-webkit-scrollbar-button {
  display: none;
  width: 0;
  height: 0;
}
::-webkit-scrollbar-track,
::-webkit-scrollbar-corner {
  background: transparent;
}
::-webkit-scrollbar-thumb {
  background: color-mix(in srgb, var(--text-muted) 30%, transparent);
  border-radius: 999px;
  border: 2px solid transparent;
  background-clip: padding-box;
}
::-webkit-scrollbar-thumb:hover {
  background: color-mix(in srgb, var(--text-muted) 56%, transparent);
  border: 1.5px solid transparent;
  background-clip: padding-box;
}
::-webkit-scrollbar-thumb:active {
  background: color-mix(in srgb, var(--brand) 65%, var(--text-muted));
}
@supports not selector(::-webkit-scrollbar) {
  * {
    scrollbar-width: thin;
    scrollbar-color: color-mix(in srgb, var(--text-muted) 36%, transparent) transparent;
  }
}
```

---

## 2. 全局零特异度表单重置（消除无 `type` 输入框的 Win32 灰框）

使用 `:where(...)` 保持 `0` 特异度：既能自动美化所有未写 `type="text"` 的 `<input>`、`<textarea>` 与 `<select>`，又不会覆盖工具类或组件专属样式。

```css
:where(
  input:not([type="checkbox"]):not([type="radio"]):not([type="range"]):not([type="file"]):not([type="color"]):not([type="button"]):not([type="submit"]):not([type="reset"]),
  select,
  textarea
) {
  font: inherit;
  font-size: 13px;
  color: var(--text-primary);
  background: var(--bg-control);
  border: 1px solid var(--border-separator);
  border-radius: var(--radius-sm);
  padding: 6px 10px;
  outline: none;
  max-width: 100%;
  transition: border-color 140ms var(--ease-out), box-shadow 140ms var(--ease-out);
}
:where(input, select, textarea)::placeholder {
  color: var(--text-muted);
}
:where(
  input:not([type="checkbox"]):not([type="radio"]):not([type="range"]),
  select,
  textarea
):focus {
  border-color: var(--brand);
  box-shadow: 0 0 0 3px var(--brand-soft);
}
textarea { width: 100%; resize: vertical; line-height: 1.55; }
textarea::-webkit-resizer {
  background: linear-gradient(
    135deg,
    transparent 52%,
    var(--border-strong) 52%,
    transparent 62%,
    var(--border-strong) 74%,
    transparent 84%
  );
}
input[type="number"]::-webkit-inner-spin-button,
input[type="number"]::-webkit-outer-spin-button {
  -webkit-appearance: none;
  margin: 0;
}
input[type="number"] {
  appearance: textfield;
  -moz-appearance: textfield;
  font-variant-numeric: tabular-nums;
}
input[type="file"]::file-selector-button {
  font: inherit;
  font-size: 12px;
  font-weight: 500;
  color: var(--text-primary);
  background: var(--bg-control);
  border: 1px solid var(--border-separator);
  border-radius: 7px;
  padding: 5px 10px;
  margin-right: 10px;
  cursor: pointer;
}
```

---

## 3. Snow-Glass `44×24` 弹性开关 & `:where()` 行内复选框

```css
.switch-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 14px;
  padding: 10px 14px;
  border-radius: 10px;
  background: var(--bg-surface-secondary);
  border: 1px solid var(--border-subtle);
  cursor: pointer;
  min-width: 0;
}
.switch-row > span {
  display: flex;
  flex-direction: column;
  min-width: 0;
  flex: 1;
}
.switch-row > span strong { font-size: 13.5px; font-weight: 500; color: var(--text-primary); }
.switch-row > span small { font-size: 11.5px; color: var(--text-muted); margin-top: 2px; line-height: 1.35; }

/* 44x24 弹性微过冲开关（零顶边泛光） */
.switch-row input[type="checkbox"],
input[type="checkbox"].sg-switch {
  appearance: none;
  -webkit-appearance: none;
  display: block;
  width: 44px;
  height: 24px;
  border-radius: 999px;
  background: var(--sg-track-off);
  position: relative;
  flex-shrink: 0;
  cursor: pointer;
  border: 0;
  padding: 0;
  box-shadow: inset 0 0 0 1px var(--border-separator);
  transition: background-color 240ms var(--ease-out), box-shadow 240ms var(--ease-out);
}
.switch-row input[type="checkbox"]::after,
input[type="checkbox"].sg-switch::after {
  content: "";
  position: absolute;
  top: 3px;
  left: 3px;
  width: 18px;
  height: 18px;
  border-radius: 999px;
  background: #f5f5f5;
  box-shadow: 0 1px 4px rgba(0, 0, 0, 0.30);
  transition: transform 320ms var(--ease-spring), box-shadow 220ms ease;
}
.switch-row input[type="checkbox"]:checked,
input[type="checkbox"].sg-switch:checked {
  background: linear-gradient(135deg, var(--sg-track-on-start), var(--sg-track-on-end));
  box-shadow: inset 0 0 0 1px rgba(255, 255, 255, 0.12);
}
.switch-row input[type="checkbox"]:checked::after,
input[type="checkbox"].sg-switch:checked::after {
  transform: translateX(20px);
}
.switch-row input[type="checkbox"]:active::after,
input[type="checkbox"].sg-switch:active::after {
  transform: scale(0.90);
}
.switch-row input[type="checkbox"]:checked:active::after,
input[type="checkbox"].sg-switch:checked:active::after {
  transform: translateX(20px) scale(0.90);
}
.switch-row input[type="checkbox"]:focus-visible,
input[type="checkbox"].sg-switch:focus-visible {
  outline: 2px solid var(--brand);
  outline-offset: 2px;
}

/* 行内 16x16 复选框（必须包在 :where() 内，特异度为 0，绝不与 .switch-row 冲突） */
:where(input[type="checkbox"]:not(.sg-switch)) {
  appearance: none;
  -webkit-appearance: none;
  width: 16px;
  height: 16px;
  border-radius: 5px;
  border: 1px solid var(--border-strong);
  background: var(--bg-control);
  display: inline-grid;
  place-items: center;
  cursor: pointer;
  flex-shrink: 0;
  margin: 0;
  vertical-align: middle;
  transition: background-color 180ms var(--ease-out), border-color 180ms var(--ease-out), transform 140ms var(--ease-spring);
}
:where(input[type="checkbox"]:not(.sg-switch)):checked {
  background: var(--brand);
  border-color: var(--brand);
}
:where(input[type="checkbox"]:not(.sg-switch)):checked::after {
  content: "";
  width: 4.5px;
  height: 8.5px;
  border: solid #ffffff;
  border-width: 0 1.8px 1.8px 0;
  transform: translateY(-0.5px) rotate(45deg);
}
```

---

## 4. `52×28` 双图标主题胶囊（`.theme-toggle`）

```html
<button type="button" class="theme-toggle" id="themeToggle" aria-label="切换深浅主题" title="切换浅色 / 深色主题">
  <span class="theme-toggle-icons" aria-hidden="true">
    <svg width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="4"/><path d="M12 2v2"/><path d="M12 20v2"/><path d="m4.93 4.93 1.41 1.41"/><path d="m17.66 17.66 1.41 1.41"/><path d="M2 12h2"/><path d="M20 12h2"/><path d="m6.34 17.66-1.41 1.41"/><path d="m19.07 4.93-1.41 1.41"/></svg>
    <svg width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 3a6 6 0 0 0 9 9 9 9 0 1 1-9-9Z"/></svg>
  </span>
  <span class="theme-switch-thumb" aria-hidden="true"></span>
</button>
```

```css
.theme-toggle {
  position: relative;
  width: 52px;
  height: 28px;
  border-radius: 999px;
  border: 0;
  padding: 0;
  flex-shrink: 0;
  cursor: pointer;
  background: var(--sg-track-off);
  box-shadow: inset 0 0 0 1px var(--border-separator);
  transition: background-color 240ms var(--ease-out);
}
.theme-toggle-icons {
  position: relative;
  z-index: 1;
  width: 100%;
  height: 100%;
  padding: 0 7px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  color: var(--text-muted);
  pointer-events: none;
}
.theme-switch-thumb {
  position: absolute;
  top: 3px;
  left: 3px;
  z-index: 2;
  width: 22px;
  height: 22px;
  border-radius: 999px;
  background: #ffffff;
  box-shadow: 0 1px 4px rgba(0, 0, 0, 0.22);
  transition: transform 320ms var(--ease-spring), background 320ms ease;
}
html[data-theme="dark"] .theme-switch-thumb {
  background: #242424;
  box-shadow: 0 0 0 1px rgba(255, 255, 255, 0.14), 0 2px 6px rgba(0, 0, 0, 0.45);
  transform: translateX(24px);
}
```

---

## 5. 分段控件（`.subtabs`）、筛选胶囊（`.chip-btn`）与按钮系统（`.btn`）

```css
/* Apple 分段选择器 */
.subtabs {
  display: inline-flex;
  align-items: center;
  gap: 2px;
  padding: 3px;
  border-radius: 9px;
  background: rgba(118, 118, 128, 0.12);
  flex-wrap: wrap;
}
html[data-theme="dark"] .subtabs { background: #1d1d1d; }
.subtab {
  border: 0;
  border-radius: 6.5px;
  padding: 5px 12px;
  font: inherit;
  font-size: 12.5px;
  font-weight: 500;
  color: var(--text-secondary);
  background: transparent;
  cursor: pointer;
  white-space: nowrap;
}
.subtab:active { transform: scale(0.97); }
.subtab.active {
  background: var(--bg-surface);
  color: var(--text-primary);
  font-weight: 600;
  box-shadow: var(--shadow-seg);
}

/* 筛选胶囊与彩色分类药丸 */
.chip-btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 5px;
  border: 1px solid var(--border-subtle);
  background: var(--bg-surface-secondary);
  color: var(--text-secondary);
  font: inherit;
  font-size: 11.5px;
  font-weight: 500;
  padding: 5px 10px;
  border-radius: 999px;
  cursor: pointer;
  white-space: nowrap;
  transition: background-color 140ms var(--ease-out), border-color 140ms var(--ease-out), color 140ms var(--ease-out);
}
.chip-btn.active {
  background: var(--brand-soft);
  border-color: var(--brand-border);
  color: var(--accent-text);
  font-weight: 600;
}
.chip-btn[data-tone="ok"] { color: var(--ok); border-color: var(--ok-border); background: var(--ok-soft); }
.chip-btn[data-tone="warn"] { color: var(--warn); border-color: var(--warn-border); background: var(--warn-soft); }
.chip-btn[data-tone="err"] { color: var(--err); border-color: var(--err-border); background: var(--err-soft); }
.chip-btn[data-tone="info"] { color: var(--info); border-color: var(--info-border); background: var(--info-soft); }
.chip-btn[data-tone].active { box-shadow: inset 0 0 0 1px currentColor; font-weight: 650; }

/* 单色高反差按钮 */
.btn, .icon-btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 6px;
  border: 1px solid var(--border-separator);
  background: var(--bg-control);
  color: var(--text-primary);
  font: inherit;
  font-size: 12.5px;
  font-weight: 500;
  padding: 6px 12px;
  border-radius: 7.5px;
  cursor: pointer;
  white-space: nowrap;
  box-shadow: 0 0.5px 1px rgba(0, 0, 0, 0.04);
  transition: background-color 120ms var(--ease-out), border-color 120ms var(--ease-out), transform 110ms var(--ease-out);
}
.btn.small { padding: 4px 10px; font-size: 12px; border-radius: 6.5px; }
@media (hover: hover) and (pointer: fine) {
  .btn:hover:not(:disabled), .icon-btn:hover:not(:disabled) { background: var(--bg-hover); }
  .btn.primary:hover:not(:disabled) { background: var(--cta-bg-hover); border-color: var(--cta-bg-hover); }
  .btn.danger:hover:not(:disabled) { background: var(--err-soft); border-color: var(--err-border); }
}
.btn:active:not(:disabled), .icon-btn:active:not(:disabled) { transform: scale(0.97); }
.btn:disabled, .icon-btn:disabled { opacity: 0.48; cursor: not-allowed; }
.btn.primary { background: var(--cta-bg); border-color: var(--cta-bg); color: var(--cta-fg); font-weight: 600; }
.btn.danger { color: var(--err); border-color: var(--err-border); background: var(--err-soft); }
.btn.ghost { background: transparent; border-color: transparent; box-shadow: none; color: var(--text-secondary); }
```

---

## 6. 渐进式浮层 `<select>` Portal（`initCustomSelects`）

无需改动业务 HTML 的 `<select id="...">` 与既有 `change` 监听；通过 `HTMLSelectElement.prototype` 描述符拦截与 `MutationObserver`，支持 JS 编程赋值、动态插入节点与全键盘导航。

```css
.sg-select-wrap {
  position: relative;
  display: inline-flex;
  align-items: center;
  max-width: 100%;
  min-width: 0;
}
.field > .sg-select-wrap { width: 100%; }
.settings-row-control > .sg-select-wrap { min-width: 130px; max-width: 260px; }
.sg-native-select {
  position: absolute !important;
  inset: 0;
  opacity: 0 !important;
  pointer-events: none !important;
  width: 1px !important;
  height: 1px !important;
  margin: 0 !important;
  padding: 0 !important;
  border: 0 !important;
}
.sg-select-trigger {
  width: 100%;
  min-height: 32px;
  display: inline-flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
  padding: 5px 10px;
  border-radius: 9px;
  border: 1px solid var(--border-separator);
  background: var(--bg-control);
  color: var(--text-primary);
  font: inherit;
  font-size: 13px;
  text-align: left;
  cursor: pointer;
  transition: border-color 140ms var(--ease-out), box-shadow 140ms var(--ease-out);
}
.sg-select-trigger:focus-visible,
.sg-select-trigger[aria-expanded="true"] {
  outline: none;
  border-color: var(--brand);
  box-shadow: 0 0 0 3px var(--brand-soft);
}
.sg-select-label { min-width: 0; flex: 1; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
.sg-select-chevron { color: var(--text-muted); flex-shrink: 0; transition: transform 240ms var(--ease-spring); }
.sg-select-trigger[aria-expanded="true"] .sg-select-chevron { transform: rotate(180deg); }

@keyframes sg-menu-in {
  from { opacity: 0; transform: scale(0.97) translateY(-4px); }
  to { opacity: 1; transform: scale(1) translateY(0); }
}
.sg-select-menu {
  position: fixed;
  z-index: 120;
  min-width: 140px;
  max-width: min(380px, calc(100vw - 24px));
  max-height: min(300px, 44vh);
  overflow-y: auto;
  padding: 5px;
  border-radius: 13px;
  background: color-mix(in srgb, var(--bg-surface) 94%, transparent);
  box-shadow: var(--shadow-popover);
  backdrop-filter: saturate(180%) blur(20px);
  -webkit-backdrop-filter: saturate(180%) blur(20px);
  transform-origin: var(--sg-menu-origin, top center);
  animation: sg-menu-in 150ms var(--ease-out);
}
.sg-select-opt {
  width: 100%;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 10px;
  padding: 7px 10px;
  border: 0;
  border-radius: 8px;
  background: transparent;
  color: var(--text-primary);
  font: inherit;
  font-size: 13px;
  text-align: left;
  cursor: pointer;
}
.sg-select-opt[aria-selected="true"] { background: var(--brand-soft); color: var(--accent-text); font-weight: 600; }
@media (hover: hover) and (pointer: fine) {
  .sg-select-opt:hover:not(:disabled):not([aria-selected="true"]) { background: var(--bg-hover); }
}
```

```js
function initCustomSelects(rootEl) {
  var doc = document;
  var scope = rootEl || doc.body;
  if (!scope) return;
  if (!window.__sgSelectReady) {
    window.__sgSelectReady = true;
    var menuEl = null;
    var activeSel = null;

    var ensureMenu = function () {
      if (menuEl && menuEl.isConnected) return menuEl;
      menuEl = doc.createElement('div');
      menuEl.id = 'sgSelectMenu';
      menuEl.className = 'sg-select-menu';
      menuEl.setAttribute('role', 'listbox');
      menuEl.hidden = true;
      doc.body.appendChild(menuEl);
      return menuEl;
    };

    var closeMenu = function (opts) {
      if (!menuEl || menuEl.hidden) return;
      var prev = activeSel;
      menuEl.hidden = true;
      menuEl.textContent = '';
      if (prev && prev._sgTrigger) {
        prev._sgTrigger.setAttribute('aria-expanded', 'false');
        if (opts && opts.restoreFocus) prev._sgTrigger.focus();
      }
      activeSel = null;
    };

    var renderOptions = function (sel) {
      var menu = ensureMenu();
      menu.textContent = '';
      Array.prototype.slice.call(sel.options || []).forEach(function (opt) {
        var btn = doc.createElement('button');
        btn.type = 'button';
        btn.className = 'sg-select-opt';
        btn.setAttribute('role', 'option');
        var selected = opt.value === sel.value && opt.selected;
        btn.setAttribute('aria-selected', selected ? 'true' : 'false');
        btn.disabled = Boolean(opt.disabled);
        var span = doc.createElement('span');
        span.textContent = opt.textContent || opt.label || opt.value || '';
        btn.appendChild(span);
        if (selected) {
          btn.insertAdjacentHTML('beforeend', '<svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M20 6 9 17l-5-5"/></svg>');
        }
        btn.addEventListener('click', function () {
          var changed = sel.value !== opt.value;
          sel.value = opt.value;
          closeMenu({ restoreFocus: true });
          if (changed) {
            sel.dispatchEvent(new Event('input', { bubbles: true }));
            sel.dispatchEvent(new Event('change', { bubbles: true }));
          }
        });
        menu.appendChild(btn);
      });
    };

    var syncTrigger = function (sel) {
      var trigger = sel && sel._sgTrigger;
      if (!trigger) return;
      var opt = (sel.selectedOptions && sel.selectedOptions[0]) || sel.options[sel.selectedIndex] || sel.options[0];
      trigger.querySelector('.sg-select-label').textContent = opt ? (opt.textContent || opt.label || opt.value || '') : '请选择…';
      trigger.disabled = Boolean(sel.disabled || (sel.closest && sel.closest('fieldset[disabled]')));
      if (activeSel === sel && menuEl && !menuEl.hidden) renderOptions(sel);
    };

    var openMenu = function (sel) {
      var trigger = sel && sel._sgTrigger;
      if (!trigger || trigger.disabled) return;
      if (activeSel === sel && menuEl && !menuEl.hidden) { closeMenu(); return; }
      closeMenu();
      activeSel = sel;
      var menu = ensureMenu();
      renderOptions(sel);
      trigger.setAttribute('aria-expanded', 'true');
      var rect = trigger.getBoundingClientRect();
      var minW = Math.max(rect.width, 150);
      menu.style.minWidth = minW + 'px';
      menu.style.left = Math.min(window.innerWidth - minW - 12, Math.max(12, rect.left)) + 'px';
      menu.hidden = false;
      var spaceBelow = window.innerHeight - rect.bottom - 12;
      var menuH = Math.min(menu.scrollHeight || 220, 300);
      if (spaceBelow < Math.min(menuH, 200) && rect.top - 12 > spaceBelow) {
        menu.style.top = Math.max(12, rect.top - menuH - 6) + 'px';
        menu.style.setProperty('--sg-menu-origin', 'bottom center');
      } else {
        menu.style.top = (rect.bottom + 6) + 'px';
        menu.style.setProperty('--sg-menu-origin', 'top center');
      }
      var cur = menu.querySelector('.sg-select-opt[aria-selected="true"]') || menu.querySelector('.sg-select-opt:not(:disabled)');
      if (cur) cur.focus({ preventScroll: true });
    };

    window.__sgEnhanceSelect = function (sel) {
      if (!sel || sel.tagName !== 'SELECT' || sel.dataset.sgEnhanced === '1' || sel.multiple || sel.size > 1 || sel.dataset.sgNative === '1') return;
      sel.dataset.sgEnhanced = '1';
      var wrap = doc.createElement('span');
      wrap.className = 'sg-select-wrap';
      if (sel.style.width && sel.style.width !== 'auto') wrap.style.width = sel.style.width;
      sel.parentNode.insertBefore(wrap, sel);
      wrap.appendChild(sel);
      sel.classList.add('sg-native-select');
      sel.tabIndex = -1;
      sel.setAttribute('aria-hidden', 'true');

      var trigger = doc.createElement('button');
      trigger.type = 'button';
      trigger.className = 'sg-select-trigger';
      trigger.setAttribute('role', 'combobox');
      trigger.setAttribute('aria-haspopup', 'listbox');
      trigger.setAttribute('aria-expanded', 'false');
      trigger.innerHTML = '<span class="sg-select-label"></span><svg class="sg-select-chevron" width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="m6 9 6 6 6-6"/></svg>';
      wrap.appendChild(trigger);
      sel._sgTrigger = trigger;

      trigger.addEventListener('click', function () { openMenu(sel); });
      trigger.addEventListener('keydown', function (ev) {
        if (ev.key === 'ArrowDown' || ev.key === 'ArrowUp' || ev.key === 'Enter' || ev.key === ' ') {
          ev.preventDefault();
          openMenu(sel);
        }
      });
      sel.addEventListener('change', function () { syncTrigger(sel); });
      new MutationObserver(function () { syncTrigger(sel); }).observe(sel, { childList: true, subtree: true, attributes: true });
      syncTrigger(sel);
    };

    if (!HTMLSelectElement.prototype.__sgHooked) {
      HTMLSelectElement.prototype.__sgHooked = true;
      ['value', 'selectedIndex'].forEach(function (prop) {
        var desc = Object.getOwnPropertyDescriptor(HTMLSelectElement.prototype, prop);
        if (desc && desc.set && desc.get) {
          Object.defineProperty(HTMLSelectElement.prototype, prop, {
            configurable: true,
            enumerable: desc.enumerable,
            get: function () { return desc.get.call(this); },
            set: function (v) { desc.set.call(this, v); if (this._sgTrigger) syncTrigger(this); }
          });
        }
      });
    }

    doc.addEventListener('pointerdown', function (ev) {
      if (!activeSel || !menuEl || menuEl.hidden) return;
      if (ev.target.closest('#sgSelectMenu') || ev.target.closest('.sg-select-wrap') === activeSel.closest('.sg-select-wrap')) return;
      closeMenu();
    });
    doc.addEventListener('keydown', function (ev) {
      if (!activeSel || !menuEl || menuEl.hidden) return;
      if (ev.key === 'Escape') { ev.preventDefault(); closeMenu({ restoreFocus: true }); }
      else if (ev.key === 'Tab') { closeMenu(); }
      else if (ev.key === 'ArrowDown' || ev.key === 'ArrowUp' || ev.key === 'Home' || ev.key === 'End') {
        var opts = Array.prototype.slice.call(menuEl.querySelectorAll('.sg-select-opt:not(:disabled)'));
        if (!opts.length) return;
        ev.preventDefault();
        var idx = opts.indexOf(doc.activeElement);
        var next = ev.key === 'Home' ? 0 : ev.key === 'End' ? opts.length - 1 : ev.key === 'ArrowDown' ? (idx + 1) % opts.length : (idx - 1 + opts.length) % opts.length;
        opts[next].focus();
      }
    });
    window.addEventListener('resize', function () { closeMenu(); }, { passive: true });
  }
  scope.querySelectorAll('select').forEach(window.__sgEnhanceSelect);
}
```
