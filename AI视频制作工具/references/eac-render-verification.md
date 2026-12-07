# 实测记录：EAC 模板复合流程验证

> 测试日期：2026-12-07
> 测试环境：EAC 0.6.0 / D:/_prodtools / Node 26.12.1
> 目的：验证 `design-resource-composition.md` 的复合流程在实操中能否走通

---

## 一、验证结果总览

| 环节 | 结果 | 说明 |
|---|---|---|
| 工具自检 | ✅ | 硬依赖齐全（Node/ffmpeg/ffprobe/Python/依赖/EAC/Playwright）|
| 工作台探活 | ✅ | `http://127.0.0.1:4173` v0.6.0 |
| 模板拉取 | ✅ | 685 条，motion 247，可渲染 46 |
| 创建项目 | ✅ | `create --template od-vt-frame-bold-poster` |
| 实际渲染 | ✅ | 5s @ 30fps → 1920×1080 h264，5.000s / 150 帧 / 352KB |
| 抽帧目检 | ✅ | 画面有真实内容，非黑屏 |
| 文案改写 | ⚠️ | 需手工改 `source/index.html`，见下文 |

**结论：链路通，可出片。**

---

## 二、发现的问题（已修入文档）

### 2.1 「247 vs 46」是硬约束

- 全部 motion 模板 **247 条**
- 有渲染源、可 `create` 出片的 **只有 46 条**
- 其余 201 条（如 `sc-*` video-shotcraft 系列）渲染源为「无」，只能看预览

**影响**：原文档按 247 条的标签分类写「覆盖开场/中段/转场/收尾」，
但可渲染池里这些标签几乎为空——Intro-outro 仅 1 条。规则已改为**按风格维度复合**。

### 2.2 可渲染池的真实分类分布

```
10s          15     Presentation  7      图形  4
叙事          3     空间  2        科技  2
手绘          2     复古  2        产品  2
Data-viz      2     概念/Marketing/Intro-outro/Explainer/Ambient 各 1
```

「10s」是时长标签不是风格标签，实际风格只有 8 类可用。

### 2.3 模板是英文的

`od-vt-frame-bold-poster` 默认输出：

```
MANIFESTO                    VOL. 04 · 2026
Make it
loud.
Make it last.
Every slide should land like a printed page — set in heavy type,
locked to one red accent, ruled in ink.
```

**中文项目必须替换全部文案**，否则直接出英文成片。这是原文档没写、实测才发现的坑。

### 2.4 模板用的是 CSS keyframes，不是 `window.__seek`

技能开头写「每镜是确定性函数 `window.__seek(t)`」，但 open-design 系模板：

- `source/index.html` 里 **没有** `window.__seek`
- 动画是纯 CSS `@keyframes` + `animation-delay` 时间线
- 引擎是 `hyperframes`（template.json 的 `engine: hyperframes`）

**两条渲染路径不通用**：
- 自建卡片 → 用 `__seek(t)` + `render_frames.js`
- EAC 模板 → 用 `eac-workbench.mjs render`，走 hyperframes

不要混用，也不要把模板源码当成自建卡片模板来改。

---

## 三、实测渲染参数

```bash
node scripts/eac-workbench.mjs create \
  --template od-vt-frame-bold-poster \
  --title "流程验证片" --fps 30
# → 项目 id 7fc0f59d-... 1920×1080 @30fps

node scripts/eac-workbench.mjs render \
  --project 7fc0f59d-... --duration 5
# → job 208d64d7-...  10%→40%→70%→90%→100% completed
```

输出位置（注意在工作台目录下，不在当前目录）：

```
<EAC_ROOT>/.eac/outputs/<projectId>/<jobId>/template-preview.mp4
```

ffprobe 实测：

```
h264 1920x1080  30fps  5.000s  577kbps  352KB  音频流 0
```

---

## 四、推荐的可渲染模板清单（46 条中挑出的常用项）

**开场 / 标题**
- `od-vt-frame-bold-poster` — 70 年代欧陆海报，红色粗衬线，冲击力强
- `od-vt-frame-bold-signal` — 信号卡风格
- `od-vt-frame-glitch-title` — 故障艺术标题
- `od-vt-frame-creative-voltage` — 分屏创意
- `od-vt-frame-electric-studio` — 电光工作室分屏

**收尾**
- `od-vt-frame-logo-outro` — 品牌 Logo 收尾（可渲染池里唯一 Intro-outro）

**风格 / 视觉语言（复合主力）**
- `01-flat-vector` 扁平矢量
- `03-isometric` 等距城市
- `12-aurora-glass` 极光玻璃
- `09-bauhaus` 几何包豪斯
- `10-synthwave` 复古合成波
- `20-pixel` 像素世界
- `05-cel-boil` 逐帧手绘
- `02-line-art` 线条艺术
- `04-3d-render` 柔感三维
- `06-collage` 杂志拼贴
- `18-hanazi` 综艺花字

**数据 / 信息**
- `od-vt-frame-pentagram-stat` 瑞士网格数据
- `od-vt-frame-data-chart-nyt` NYT 风图表
- `od-frame-flowchart-sticky` 便利贴流程图

**产品 / 宣传**
- `od-motion-product-promo`
- `motion-promo-film`（12s 经典）
- `motion-promo-film-v2`（65s 电影舞台）
- `od-video-shortform`

---

## 五、复合使用的最小可执行步骤

1. `templates --kind motion --renderable --limit 60` 拉全可渲染池
2. 从 8 个风格类里挑 **≥3 个**，每个 1–2 条
3. 每条的 `source/index.html` 复制到工程目录后改写：文案、字体、配色、节奏
4. 逐条 `create` + `render`，时长按分镜定
5. 用 `frames_to_mp4.py` / `assemble.py` 拼装，其余流程照第三节
