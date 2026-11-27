---
name: graphite-console-ui
description: Graphite Console UI（纯正石墨炭黑无偏色 · 仿苹果分组内嵌 · 弹性控件与工作台交互 UI 设计系统）。以 R=G=B 纯中性石墨炭黑/纸白双主题（零蓝紫偏色、零顶边泛光）、macOS 可折叠一级侧栏与二次侧栏 Master-Detail 分栏（悬停即看预览 + 双层胶囊筛选）、Apple 系统设置内嵌行（Grouped Inset Rows）、统一圆角可折叠面板（.sg-disclosure）、Snow-Glass 弹性开关与自定义浮层下拉框、无箭头胶囊滚动条及严格等高对称卡片为核心；适用于设计或重构管理后台、中控台、AI Agent 控制台、设置中心、日志/会话审阅台与桌面级 Web 工具应用。Trigger cues: graphite-console-ui, Graphite Console UI, 石墨控制台, 炭黑控制台, 极简中控台, 仿苹果设置页, 管理后台 UI, 控制台改造, 二次侧边栏, Master-Detail 工作台.
---

# Graphite Console UI (`graphite-console-ui`)

**Graphite Console UI** 是一套专为**高密度桌面级工作台、管理后台、AI 中控台、设置中心与日志审阅台**打造的双主题 UI/UX 设计系统。（若目标为产品落地页、视觉展示页或 WebGL 光学折射场景，请改用同系列展示向设计系统 `snow-glass-ui`。）

它由三层支柱共同构成：
1. **纯正无彩色石墨炭黑 / 纸白骨架**：严格保持 `R = G = B` 纯中性灰度，彻底剔除蓝灰/紫灰偏色与刺眼白边泛光。
2. **Apple System Settings 信息架构**：可折叠 macOS 一级侧栏、`⌘K` Spotlight 跳查、二次侧栏（Master-Detail + 悬停即看预览）、分组内嵌行（Grouped Inset Rows）与统一圆角折叠面板（`.sg-disclosure`）。
3. **Snow-Glass 弹性交互与原生控件全替代**：`44×24` 弹性微过冲开关、`52×28` 双图标主题胶囊、渐进式浮层 `<select>` Portal、无箭头 `7px` 胶囊滚动条与零特异度表单重置，消灭 Windows Chromium 下一切 Win32 原生丑陋控件。

---

## 核心令牌速查表 · Core Token Summary

| 语义角色 | Dark Mode（纯正炭黑 `R=G=B`） | Light Mode（中性纸白 `R=G=B`） | 用途边界 |
| :--- | :--- | :--- | :--- |
| `--bg-canvas` | `#181818` | `#f9f9f9` | 主画布与吸顶顶栏基底 |
| `--bg-sidebar` | `#161616` | `#f2f2f2` | 左侧一级导航栏 |
| `--bg-surface` | `#222222` | `#ffffff` | 分组卡片、KPI、Master 栏、Detail 面板 |
| `--bg-surface-secondary` | `#282828` | `#f4f4f4` | 嵌套子卡片、模式磁贴、表格表头 |
| `--bg-sunken` | `#1c1c1c` | `#ececec` | 代码块、图标圆底、快捷键徽标 |
| `--bg-control` | `#2e2e2e` | `#ffffff` | 输入框、自定义下拉触发器、次级按钮 |
| `--bg-active-row` | `#282828` | `#e8e8e8` | 侧栏选中态、Master 列表当前项 |
| `--text-primary` | `#ececec` | `#171717` | 标题、正文阅读内容、日志/关系/表格主体 |
| `--text-secondary` | `#b0b0b0` | `#525252` | 次级标签、表头、分组标题 |
| `--text-muted` | `#7e7e7e` | `#808080` | 辅助说明 `.settings-desc`（绝不用于大段正文） |
| `--border-subtle` | `rgba(255,255,255,0.075)` | `rgba(0,0,0,0.07)` | 卡片与磁贴外轮廓（替代生硬实线边框） |
| `--border-separator` | `rgba(255,255,255,0.095)` | `rgba(0,0,0,0.095)` | 内嵌行 `16px` 缩进分割线、控件描边 |
| `--cta-bg` / `--cta-fg` | `#ececec` / `#141414` | `#171717` / `#ffffff` | 单色高反差主按钮（Primary CTA） |
| `--brand`（克制微点缀） | `#5b8fe8` | `#3b7be6` | 仅用于聚焦环、选中勾选、深色开启态开关轨道 |

- **圆角阶梯**：容器 `--radius-group: 16px` · 磁贴 `--radius-tile: 16px` · 嵌套/控件 `--radius: 12px` · 输入框 `--radius-sm: 8px` · 胶囊 `999px`。
- **动效曲线**：`--ease-out: cubic-bezier(0.16, 1, 0.3, 1)` · `--ease-spring: cubic-bezier(0.22, 1.35, 0.3, 1)` · `--ease-drawer: cubic-bezier(0.32, 0.72, 0, 1)`。

---

## 按需查阅完整蓝图 · Progressive Disclosure

- **色彩、阴影、排版与主题/性能控制器**：[tokens-and-surfaces.md](./references/tokens-and-surfaces.md)
- **滚动条、表单重置、Snow-Glass 开关、Theme 胶囊与浮层 `<select>` JS**：[components-and-controls.md](./references/components-and-controls.md)
- **双侧栏架构、Master-Detail 悬停预览缓存、分组内嵌行与 `.sg-disclosure`**：[layouts-and-ergonomics.md](./references/layouts-and-ergonomics.md)
- **完整双主题交互演示（零依赖单文件）**：[nexus-console-showcase.html](./examples/nexus-console-showcase.html)
- **极简控制台启动样板（零依赖单文件）**：[reference-starter.html](./examples/reference-starter.html)

---

## 十条铁律 · Anti-Pattern Guardrails (Do & Don't)

1. **拒绝蓝灰冒充炭黑**：严禁使用 `#0f172a`、`#14161e`、`#1e293b` 作为深色背景或表面；中性灰阶必须满足 `R = G = B`（`#161616` / `#181818` / `#222222` / `#282828` / `#2e2e2e`）。
2. **零顶边白光泛光（Zero Top-Edge Glare）**：严禁在深色卡片、按钮、下拉框、开关上叠加 `inset 0 1px 0 rgba(255,255,255,...)` 顶边高光；层级分离仅靠 `0 0 0 1px var(--border-subtle)` 与向下柔和投影。
3. **正文必须高对比度可读**：所有实际阅读内容（消息正文、日志详情、关系描述、表格数据）必须使用 `--text-primary`（`#ececec` / `#171717`），绝不用暗淡灰色充当阅读正文。
4. **彻底消灭 Windows 原生 OS 控件残影**：
   - 使用 `:where(input:not([type="checkbox"]):not([type="radio"])..., textarea)` 做全局零特异度兜底，避免漏写 `type="text"` 的 `<input>` 退化成 Win32 灰框。
   - `scrollbar-width: thin` 必须隔离在 `@supports not selector(::-webkit-scrollbar)` 内，否则 Chromium 121+ 会禁用 `::-webkit-scrollbar-button { display: none; }` 并恢复原生 ▲/▼ 箭头。
   - 用 `initCustomSelects()` 渐进增强所有 `<select>` 为毛玻璃浮层列表。
5. **零特异度防止开关被压扁**：行内 `16×16` 复选框规则必须包裹在 `:where(input[type="checkbox"]:not(.sg-switch))` 中，确保 `.switch-row input[type="checkbox"]`（`44×24` 弹性胶囊开关）永不被覆盖成小方块；禁止使用原版 iOS 荧光绿开关。
6. **拒绝「只换皮不改骨」的重构**：改造旧后台时，必须移除方框 `<fieldset>` 边框、散落各处的保存按钮和堆叠表单，改为 `.settings-group.flush`（`min-height: 46px`、`16px` 缩进分割线）与底部悬浮 `.unsaved-bar`。
7. **用二次侧栏与悬停即看替代翻页和点击地狱**：遇到 4 个以上子模块或列表-详情页时，拆出二级导航或 `.split-pane`（`280–316px` 粘性 `.master-list` + 最多两层筛选胶囊），并在桌面端（`(hover: hover) and (pointer: fine)`）启用 `90ms` 悬停防抖预览 + `Map` 缓存，鼠标掠过即可在右侧阅读详情。
8. **用 `.sg-disclosure` 系统性折叠低频参数**：所有高级参数、重复配置组、多行规则列表一律收进 `16px` 圆角 `details.sg-disclosure`（`22×22` 圆形右箭头徽标，展开顺滑旋转 `90deg`）。
9. **同排小模块严格等高对称**：`.kpi-row`、`grid-2-sym`、`grid-3-sym` 与 `.mode-grid` 必须设置 `align-items: stretch` 且子卡片设为 `display: flex; flex-direction: column; height: 100%`，禁止同排卡片高矮不一。
10. **克制动效与性能降级**：严禁 `transition: all`、`scale(0)` 与 `ease-in`；所有 `:hover` 规则包裹在 `@media (hover: hover) and (pointer: fine)` 中；提供 `data-perf="performance"`（关闭 `backdrop-filter` 与进场动画）及 `prefers-reduced-motion: reduce` 支持。

---

## 执行核对清单 · 6-Step Execution Checklist

1. **盘点契约**：若为既有页面改造，先列出所有业务 ID、事件回调、API 路由与持久化键名，保持 JS 契约不变。
2. **注入令牌与 OS 重置**：写入 `:root` 与 `html[data-theme="dark"]` 变量、`<head>` 无闪烁主题引导脚本、无箭头滚动条与 `:where()` 全局表单重置。
3. **重构窗口骨架**：落地可折叠 `248px↔64px` 一级侧栏、`⌘K` Spotlight 跳查、52px 磨砂顶栏及必要的二次侧栏 / `.split-pane`。
4. **重组内容与控件**：将零散设置迁入 `.settings-group.flush`、低频块收进 `details.sg-disclosure`、开关统一为 `.switch-row`、同排卡片启用等高对称网格，并接入悬浮 `.unsaved-bar`。
5. **挂载渐进增强 JS**：调用 `initCustomSelects()` 接管动态与静态 `<select>`，为列表工作台挂载 `bindHoverPreview()`（含 `Map` 缓存与输入保护）。
6. **静态与视觉审计**：确认无蓝偏色、无顶边泛光、无 `transition: all`、无 `scale(0)`、无原生 `<select>` 或 Win32 滚动条箭头泄露，深浅双主题与窄屏响应式均正常。
