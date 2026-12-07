# 设计阶段：资源库复合使用方法

> **定位**：本文件在**设计阶段**按需读取，不常驻。
> **目的**：把 EAC 内置模板库与外部参考资源库**复合使用**，避免单一模板套用。
> **反同质化的正确对象**：本机**自己历史项目**的视觉体系与分镜设计。
> 参考库是**方法论与灵感来源**，不是可复制对象；恰恰是打破单一的手段。

---

## 一、为什么必须复合

单模板套用会让每条片子长得一样：同一个开场、同一种转场、同一套字卡节奏。
EAC 模板库有 **579 条、46 个细分类**，足够支撑差异化；不用等于浪费。

**判断标准**：一条成片里，设计元素应来自**至少 3 个不同来源**：
EAC 内置模板 + 外部参考库方法 + 本项目原创推导。
其中 EAC 模板应覆盖**开场 / 中段 / 转场 / 收尾**中的至少 3 个环节。

---

## 二、EAC 内置模板库（首选，已可用）

### 2.1 规模与分类

| kind | 条数 | 可渲染 | 用途 |
|---|---|---|---|
| `motion` | **247** | **46** | 镜头、转场、字卡、动效（主用） |
| `website` | 191 | — | 界面演示、网页类画面 |
| `deck` | 81 | — | 演示稿类版面 |
| `image` | 47 | — | 静态设计、封面、海报 |
| `document` | 13 | — | 文档版式 |

> **247 vs 46 是两回事**：247 是全部模板（含只能看预览的参考件），
> 46 是有渲染源、能真正 `create` 出片的。出片只看 46。
> `website/deck/document/image` **不走这条渲染链**，属于设计工作台。

### 2.2 查询命令

```powershell
# 全部 motion 模板
node scripts/eac-workbench.mjs templates --kind motion --limit 300

# 只要渲染源可用的（能直接出片）
node scripts/eac-workbench.mjs templates --kind motion --renderable

# 看某条样片
# 输出里会给出 preview.mp4 地址，浏览器直接打开

# 模板画廊（可视化点选）
# http://127.0.0.1:4173/?view=templates&mode=edit&kind=motion
```

### 2.3 复合使用规则

> ⚠️ **实测前提（2026-12-07 验证）**：可渲染池只有 **46 条**，且分布极不均匀——
> `Presentation 7 / 图形 4 / 叙事 3 / 空间 2 / 科技 2 / 手绘 2 / 复古 2 / 产品 2 / Data-viz 2`，
> 其余各 1 条。**「开场与品牌」「转场」「收尾」在可渲染池里几乎为空**（仅 `od-vt-frame-logo-outro` 一条 Intro-outro）。
> 因此规则按**可渲染池的真实构成**制定，不按 247 条的标签分类制定。

1. **风格维度优先**：从「图形 / 叙事 / 空间 / 科技 / 手绘 / 复古 / 产品 / Data-viz」中选 **≥3 个不同风格**，
   每个风格用 1–2 条模板，避免全片同一视觉语言。
2. **环节分工靠组合，不靠标签**：开场用短时长模板（如 `od-vt-frame-logo-outro`、`od-vt-frame-bold-poster`、
   `od-vt-frame-glitch-title`）承担；中段用风格模板（`01-flat-vector`、`03-isometric`、`12-aurora-glass` 等）；
   转场用「图形」类（`07-liquid`、`08-morph`）兼任；收尾复用 `od-vt-frame-logo-outro`。
3. **单条片子 ≥3 条模板、≥3 个不同风格**，且**同一模板不得重复用于全片所有镜头**。
4. **247 条里的非渲染模板只作视觉参考**：`sc-*` 系列（video-shotcraft 来源）渲染源为「无」，
   可看预览理解手法，但**不能 create 出片**，选它们会导致渲染失败。
5. **模板是起点不是终点**：选定后在 `create` 产出的源码上按本项目视觉体系改写。
   **实测警告**：`open-design` 系模板默认是**英文文案**（如 `bold-poster` 输出 "Make it loud. Make it last."），
   中文项目必须替换全部文案、字体与配色，否则直接出现英文成片。
6. **优先 `--renderable`**：出片只能用这 46 条。

### 2.4 反同质化检查（对着历史项目）

设计定稿前逐项对照**本项目之前做过的片子**：

- [ ] 开场结构与上一条是否雷同（同位置 Logo 动画、同款转场）？
- [ ] 转场手法是否重复了历史最常用的那一种？
- [ ] 字卡出现节奏（每几秒一次）是否和历史一致？
- [ ] 配色是否又回到了历史默认色板？
- [ ] 分镜的景别序列是否可套用历史模板？

命中任何一项，**换模板或换推导逻辑**，而不是微调。

---

## 三、外部参考库（方法层，按需读取）

路径：仓库 `外部技能精简层/`，或本机解压后的对应目录。
**这些是思路来源，要提炼方法，不复制版式。**

### 3.1 品牌与视觉方向

| 资源 | 路径 | 怎么用 |
|---|---|---|
| `awesome-design-md`（100+ 品牌） | `VoltAgent-awesome-design-md/` | 看**同一行业**的品牌如何定义视觉语言，提炼其**推导逻辑**（如：为什么这个品牌用高对比无衬线）。**不要照搬具体配色或版式**。 |
| `brand-guidelines` | `anthropics-skills/skills/brand-guidelines/` | 品牌规范方法：色彩、字体、间距体系如何成文 |
| `theme-factory` | `anthropics-skills/skills/theme-factory/` | 主题生成方法，用于快速建立统一视觉变量 |
| `ui-ux-pro-max-skill` | `nextlevelbuilder-ui-ux-pro-max-skill/` | 界面与版式的系统化设计（7 个技能，含 brand/design/banner） |

> ⚠️ `awesome-design-md` 是**资料库不是技能**（无 SKILL.md）。正确用法：
> 挑 2–3 个**同题材**案例，分析其视觉决策依据，再结合本项目题材重新推导。
> 直接套用会造成跨项目雷同，也违反本技能的反同质化原则。

### 3.2 动效与节奏

| 资源 | 路径 | 怎么用 |
|---|---|---|
| `emilkowalski-skills`（21 个） | `emilkowalski-skills/skills/` | 动效工艺：`animate`、`animation-performance`、缓动与时长规范 |
| `impeccable` | `pbakaus-impeccable/.claude/skills/impeccable/` | 设计质量审查标准（Apache-2.0） |
| `taste-skill` | `Leonxlnx-taste-skill/skills/taste-skill/` | 审美判断与取舍方法 |

配合本技能 `references/motion-and-layout-craft.md`（动效七条、版式五条）使用。

### 3.3 图形、图表与版式

| 资源 | 路径 | 怎么用 |
|---|---|---|
| `diagram-design` | `cathrynlavery-diagram-design/skills/diagram-design/` | 图示与流程图的版式方法 |
| `archify`（6 个） | `tt-a1i-archify/.agents/skills/` | 架构图与信息结构可视化 |
| `hallmark` | `Nutlope-hallmark/skills/hallmark/` | 版式与信息层级 |
| `frontend-slides` | `zarazhangrui-frontend-slides/plugins/frontend-slides/skills/frontend-slides/` | 分屏与页面节奏；只取 `SKILL.md` 的方法，不用其模板包 |

### 3.4 可生成素材的辅助

| 资源 | 路径 | 限制 |
|---|---|---|
| `algorithmic-art` | `anthropics-skills/skills/algorithmic-art/` | 生成程序化图形，适合背景与纹理 |
| `clone-website` | `JCodesMore-ai-website-cloner-template/.agents/skills/clone-website/` | **仅学习其方法**；涉及第三方页面授权与内容真实性，不得克隆他站上线 |

---

## 四、复合使用的最小工作流

在预备问答答完、进入制作前，补齐这段设计推导并写入 `工程/规格.md`：

```markdown
## 视觉推导
- 题材 / 播放场景 / 观众：
- 参考的品牌案例（2–3 个，来自 awesome-design-md）：
  - 提炼的推导逻辑（不是配色）：
- 动效基调（来自 emilkowalski / motion-and-layout-craft）：
- 本片视觉变量：主色 / 辅色 / 字体 / 圆角 / 留白比例
- 与历史项目的差异点（逐条）：

## 模板分工
| 环节 | 模板 id | 细分类 | 改写要点 |
|---|---|---|---|
| 开场 | | 开场与品牌 | |
| 中段 | | 数据与指标 / 界面登场 | |
| 转场 | | 转场 | |
| 收尾 | | 收尾 | |
```

**自检**：
- 模板风格细分类 ≥ 3 个（从「图形/叙事/空间/科技/手绘/复古/产品/Data-viz」中数）✅
- 与历史项目差异点 ≥ 3 条 ✅
- 每个模板都写了改写要点（含中文文案替换）✅

不满足则重新推导，不得进入渲染。

### 4.1 已验证可用的模板（46 条可渲染池实样）

开场/标题类：`od-vt-frame-bold-poster`、`od-vt-frame-bold-signal`、`od-vt-frame-glitch-title`、
`od-vt-frame-creative-voltage`、`od-vt-frame-electric-studio`

收尾：`od-vt-frame-logo-outro`

风格类（按视觉语言分）：`01-flat-vector`（扁平矢量）、`03-isometric`（等距城市）、
`12-aurora-glass`（极光玻璃）、`09-bauhaus`（几何包豪斯）、`10-synthwave`（复古合成波）、
`20-pixel`（像素世界）、`05-cel-boil`（逐帧手绘）、`02-line-art`（线条艺术）、
`04-3d-render`（柔感三维）、`06-collage`（杂志拼贴）、`18-hanazi`（综艺花字)

数据/信息：`od-vt-frame-pentagram-stat`、`od-vt-frame-data-chart-nyt`、`od-frame-flowchart-sticky`

产品/宣传：`od-motion-product-promo`、`motion-promo-film`、`motion-promo-film-v2`、`od-video-shortform`

> 完整清单用 `node scripts/eac-workbench.mjs templates --kind motion --renderable --limit 60` 拉取。

---

## 五、常见误区

| 误区 | 正解 |
|---|---|
| 「反同质化」= 不用参考库 | 反的是**自己历史项目**的复制；参考库是打破单一的手段 |
| 一套模板改配色就交 | 必须跨环节、跨细分类复合，且逐环节改写 |
| 把 `awesome-design-md` 当技能调 | 它是资料库，只能读，不能触发 |
| 用 579 条模板里的同一条套全片 | 全片同一模板是典型单一化 |
| 只挑 `--renderable` | 视觉参考可挑任意模板，出片才必须 renderable |
