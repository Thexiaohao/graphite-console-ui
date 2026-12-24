# Graphite Console UI (`graphite-console-ui`)

> 纯正石墨炭黑无偏色 · 仿苹果分组内嵌 · Snow-Glass 弹性控件与双侧栏悬停预览工作台 UI 设计系统 Skill · Achromatic Graphite & Apple-Settings Workbench Design System Skill

**Graphite Console UI** 是一套开箱即用的 AI Coding Agent UI/UX 设计与重构技能（Skill），专注于打造**高密度桌面级中控台、管理后台、设置中心与实时审阅工作台**。它与展示向设计系统 [`snow-glass-ui`](https://github.com/Thexiaohao/snow-glass-ui) 互为姊妹篇：前者服务于产品落地页与光学玻璃视觉表达，后者专注于日常高频操作的控制台人体工学与零原生残影细节。

---

## 核心设计支柱 · Core Design Pillars

1. **纯正无彩色炭黑 / 纸白双主题（True-Neutral `R = G = B`）**：深色严格采用 `#161616` / `#181818` / `#222222` / `#282828` / `#2e2e2e` 中性炭黑，浅色采用 `#f9f9f9` / `#f2f2f2` / `#ffffff`，彻底剔除蓝灰/紫灰偏色；主体阅读正文强制使用 `--text-primary`（`#ececec` / `#171717`），保证长时间审阅不疲劳。
2. **零顶边泛光表面层级（Zero Top-Edge Glare）**：严禁在深色卡片、按钮、开关上叠加 `inset 0 1px 0` 白色顶边高光，仅以极微轮廓 `0 0 0 1px var(--border-subtle)` 与柔和向下投影区分层级。
3. **macOS 可折叠一级侧栏 + `⌘K` Spotlight**：`248px ↔ 64px` 图标轨折叠、顶部圆形 Profile 卡、单色导航项与底部实时连接状态点。
4. **二次侧栏 & Master-Detail 悬停即看工作台**：遇到多子模块或列表-详情页时，采用粘性 `.master-list`（搜索 + 最多两层紧凑药丸筛选）+ 右侧详情，桌面端支持 `90ms` 悬停防抖与 `Map` 缓存即看，无需逐条点击。
5. **Apple 系统设置分组内嵌行（Grouped Inset Rows）**：用 `16px` 圆角 `.settings-group.flush` 与 `16px` 缩进分割线取代方框 `<fieldset>` 与堆叠表单，配合底部悬浮 `.unsaved-bar` 统一提交。
6. **统一圆角折叠面板（`details.sg-disclosure`）**：收拢低频与高级参数，右上角 `22×22` 圆形箭头徽标在展开时顺滑旋转 `90°`。
7. **100% 替代 Windows 原生 OS 控件**：无箭头 `7px` 胶囊滚动条（`@supports not selector(::-webkit-scrollbar)` 隔离防回退）、`:where()` 零特异度全局表单重置、`44×24` Snow-Glass 弹性开关（`:where()` 保护行内复选框不被压扁）、`52×28` 双图标主题胶囊与渐进式浮层 `<select>` Portal。
8. **严格等高对称与性能降级**：`.kpi-row`、`grid-3-sym` 与 `.mode-grid` 强制 `align-items: stretch` 等高对齐，并提供一键切换 `data-perf="performance"` 流畅模式。

---

## 仓库结构 · Repository Layout

```text
graphite-console-ui/
├── SKILL.md                             # Agent 技能主入口、令牌速查、十条铁律与 6 步核对清单
├── references/
│   ├── tokens-and-surfaces.md           # 双主题 R=G=B 变量、无泛光阴影、排版规范与主题/性能控制器
│   ├── components-and-controls.md       # 胶囊滚动条、零特异度表单、弹性开关、主题胶囊与浮层 <select> JS
│   └── layouts-and-ergonomics.md        # 双侧栏矩阵、悬停即看 Map 缓存、分组内嵌行、.sg-disclosure 与对称网格
├── examples/
│   ├── nexus-console-showcase.html      # 完整双主题交互演示（星枢网关中控台，零依赖单文件）
│   └── reference-starter.html           # 极简控制台启动样板（零依赖单文件）
├── LICENSE
└── README.md
```

---

## 安装与使用 · Installation & Usage

### 方式一：本地克隆到 Agent Skills 目录

```bash
# Antigravity
git clone https://github.com/Thexiaohao/graphite-console-ui.git ~/.gemini/config/skills/graphite-console-ui

# Claude Code
git clone https://github.com/Thexiaohao/graphite-console-ui.git ~/.claude/skills/graphite-console-ui
```

### 方式二：通过 Skills CLI 安装

```bash
npx skills add Thexiaohao/graphite-console-ui
```

### 浏览器直接预览交互示例

直接用任意现代浏览器打开 [`examples/nexus-console-showcase.html`](./examples/nexus-console-showcase.html)（或极简样板 [`examples/reference-starter.html`](./examples/reference-starter.html)），即可交互体验深浅双主题 `420ms` 同步切换、`⌘K` 搜索跳查、Master-Detail 悬停即看预览、Apple 内嵌设置行与 `.sg-disclosure` 折叠面板。

### 本地校验

本仓库为纯静态零依赖 Skill，无 `package.json`、第三方依赖或构建步骤。修改示例后可提取内联 `<script>` 执行语法检查：

```bash
python3 - <<'PY'
import re, subprocess, tempfile
from pathlib import Path
for path in sorted(Path('examples').glob('*.html')):
    for script in re.findall(r'<script[^>]*>(.*?)</script>', path.read_text(), re.S):
        with tempfile.NamedTemporaryFile('w', suffix='.js', delete=False) as f:
            f.write(script)
            tmp = f.name
        subprocess.run(['node', '--check', tmp], check=True)
        Path(tmp).unlink()
print('inline scripts syntax OK')
PY
```

---

## 许可证 · License

[MIT](./LICENSE) © 2026 [Thexiaohao](https://github.com/Thexiaohao)
