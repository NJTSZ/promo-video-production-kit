# 宣传片制作整合包

> **确定性 HTML 逐帧渲染 + ffmpeg 帧级装配** 的完整制作环境。
> 面向：企业/政务宣传片、会议室展厅循环暖场片、系统产品展示片。
> 特点：时长精确到帧、图表动画可控、真实素材与图形卡混合、女声旁白+字幕、真实曲目无缝循环。

本仓库是**方法层 + 配置指南**，不含二进制、依赖目录与素材。

---

## 快速开始

```bash
# 1. 克隆
git clone https://github.com/NJTSZ/promo-video-production-kit.git
cd promo-video-production-kit

# 2. 装运行时（详见下方「环境配置」）
#    Node >= 22  /  Python >= 3.12  /  ffmpeg 7.x  /  git

# 3. 装技能
#    把 AI视频制作工具/ 整个目录复制到你的技能目录
```

---

## 仓库结构

```
.
├── README.md                    ← 你正在看的这份：安装与配置
├── AI视频制作工具/               ← 主技能（MIT，56 文件）
│   ├── SKILL.md                 ← 常驻主文件（17.5KB，219 行）先读这个
│   ├── README.md
│   ├── UPDATE-NOTES.md
│   ├── references/              ← 19 个参考文档，按需读取
│   ├── scripts/                 ← 可执行脚本（见下表）
│   └── examples/                ← 配置示例
└── 外部技能精简层/               ← 11 个上游设计/前端技能方法层（786 文件）
    ├── anthropics-skills/
    ├── pbakaus-impeccable/       (Apache-2.0)
    ├── tt-a1i-archify/           (Apache-2.0 + MIT)
    ├── emilkowalski-skills/
    ├── cathrynlavery-diagram-design/
    ├── Leonxlnx-taste-skill/
    ├── Nutlope-hallmark/
    ├── nextlevelbuilder-ui-ux-pro-max-skill/
    ├── zarazhangrui-frontend-slides/
    ├── VoltAgent-awesome-design-md/
    └── JCodesMore-ai-website-cloner-template/
```

> 详细资源清单、版本号、授权矩阵见云端仓库根目录的 `README.md` 之外，
> **主技能目录内的 `README.md` 是技能自身说明**，两者不冲突。

---

## 环境配置

### 1. 运行时

| 资源 | 版本要求 | 下载 |
|---|---|---|
| **Node.js** | ≥ 22（实测 v24.18.0） | https://nodejs.org/ |
| **npm** | 随 Node（实测 11.16.0） | — |
| **Python** | ≥ 3.12（实测 3.12.13） | https://www.python.org/downloads/ |
| **git** | 任意较新版本 | https://git-scm.com/ |
| **ffmpeg / ffprobe** | 7.x | https://www.gyan.dev/ffmpeg/builds/ 或 https://github.com/BtbN/FFmpeg-Builds |

**ffmpeg 必须加入 `PATH`**，自检：

```bash
ffmpeg -version
ffprobe -version
```

> ⚠️ 本机实测构建含 `--enable-gpl --enable-libx264`，属 **GPL 构建**。
> 分发时不要内嵌该二进制，只给下载链接。

### 2. Python 依赖

```bash
pip install pillow==11.3.0 numpy==2.5.4 edge-tts==7.3.1 python-docx==1.2.0 python-pptx==1.0.2
```

| 包 | 用途 |
|---|---|
| Pillow | 字幕 PNG、联络表、图像处理 |
| NumPy | 音频响度与数据处理 |
| edge-tts | 配音合成 |
| python-docx | 分镜与交付文档 |
| python-pptx | 演示稿类产出 |

### 3. 渲染依赖（关键）

```bash
npm install playwright
npx playwright install chromium
```

Playwright 是**渲染硬依赖**，浏览器统一由它管理。

> ⚠️ 已知限制：若用 `NODE_PATH` 方式解析，**仅 CommonJS 可用**，
> `import` 形式会报 `ERR_MODULE_NOT_FOUND`（ESM 不读 `NODE_PATH`）。
> 推荐改为正常的本地依赖安装。

### 4. EAC 工作台（核心，必装）

| 项 | 值 |
|---|---|
| 上游 | https://github.com/Ebony-Vinyl/EAC-design-world |
| 实测版本 | `0.6.0` |
| 授权 | **AGPL-3.0-or-later** |
| 作用 | 模板库检索、可渲染模板、视觉模板选择页、逐帧渲染宿主 |

```bash
git clone https://github.com/Ebony-Vinyl/EAC-design-world.git
cd EAC-design-world
npm install
node src/server.mjs          # 入口 http://127.0.0.1:4173/
```

自检：

```bash
node scripts/doctor.mjs
node scripts/smoke.mjs
```

> ⚠️ **AGPL-3.0 义务**：如果你分发 EAC 本体或其衍生作品，
> 须提供完整对应源码、保留 LICENSE 与 THIRD_PARTY_NOTICES、标注修改。
> 即使不打包、仅架成网络服务对外提供，也触发同等义务。
> 本仓库只给上游链接，不含 EAC 代码，因此不承担该义务。

### 5. 可选：字幕工具

本机实测 **无 libass**。缺少时字幕走 `PIL 透明 PNG + overlay` 降级路径，
技能内的 `scripts/build_subs.py` 已支持该路径，无需额外安装。

---

## 主技能脚本速查

| 脚本 | 语言 | 用途 |
|---|---|---|
| `assemble.py` | Python | 帧序列 + 音频合成成片 |
| `frames_to_mp4.py` | Python | 帧目录转 MP4 |
| `build_subs.py` | Python | 生成字幕（PNG 降级路径） |
| `build_subs_cues.py` | Python | 字幕时间轴切分 |
| `check_subtitle_band.py` | Python | 字幕安全区检查 |
| `bake_lut.py` | Python | 调色 LUT 烘焙 |
| `bgm_seamless.py` | Python | 配乐无缝循环（等功率交叉） |
| `eac-workbench.mjs` | Node | EAC 工作台交互 |
| `eac-picker.mjs` | Node | 视觉模板选择 |
| `fetch-assets.mjs` | Node | 素材抓取与登记 |
| `layout_check.mjs` | Node | 版式校验 |
| `geom_audit.mjs` | Node | 几何审计 |
| `audit_overlaps.mjs` | Node | 元素重叠检查 |

---

## 安装到 DSH（DeepSeek Harness）

技能目录约定放在：

```
~/.dsh/skills/<技能名>/
```

```bash
# 单一技能
cp -r AI视频制作工具 ~/.dsh/skills/

# 或全部外部技能
cp -r 外部技能精简层/* ~/.dsh/skills/
```

重启 DSH 后，技能会被自动加载。
调用方式：对话中说「做一条 N 秒的宣传片」「找素材」「配图」等，技能会被触发。

---

## 授权

本整合包包含多个来源，**逐项授权见各目录内 LICENSE 文件**。

| 部分 | 授权 |
|---|---|
| `AI视频制作工具/` | MIT（自有） |
| `外部技能精简层/` 11 个来源 | 见下 |
| EAC 工作台 | AGPL-3.0（**不含在本仓库**） |
| ffmpeg | GPL 构建（**不含在本仓库**） |

### 外部技能来源

| 来源 | 上游 | 授权 |
|---|---|---|
| pbakaus/impeccable | https://github.com/pbakaus/impeccable | Apache-2.0 |
| emilkowalski/skills | https://github.com/emilkowalski/skills | MIT |
| cathrynlavery/diagram-design | https://github.com/cathrynlavery/diagram-design | MIT |
| Leonxlnx/taste-skill | https://github.com/Leonxlnx/taste-skill | MIT |
| Nutlope/hallmark | https://github.com/Nutlope/hallmark | MIT |
| tt-a1i/archify | https://github.com/tt-a1i/archify | Apache-2.0 + MIT |
| nextlevelbuilder/ui-ux-pro-max-skill | https://github.com/nextlevelbuilder/ui-ux-pro-max-skill | MIT |
| zarazhangrui/frontend-slides | https://github.com/zarazhangrui/frontend-slides | MIT |
| VoltAgent/awesome-design-md | https://github.com/VoltAgent/awesome-design-md | MIT |
| JCodesMore/ai-website-cloner-template | https://github.com/JCodesMore/ai-website-cloner-template | MIT |
| anthropics/skills | https://github.com/anthropics/skills | Apache-2.0 |

均为 **2026-12-07 主干快照**，未固定 commit；要最新版请直接取上游。

### 再分发义务

1. **MIT**：保留原文 LICENSE 与版权声明，不得删除作者署名。
2. **Apache-2.0**：保留 LICENSE 与 NOTICE；**修改过的文件须标注修改说明**。
3. **AGPL-3.0**：分发 EAC 或衍生作品须提供完整源码，网络服务同样触发。
4. **GPL 构建 ffmpeg**：内嵌二进制需提供对应源码获取方式。

---

## 内容使用提醒

- **`VoltAgent/awesome-design-md`** 是 100+ 品牌的 DESIGN.md 合集（218 文件），
  **不是可执行技能**。直接套用他人品牌风格会造成同质化，且部分品牌规范有独立使用限制。
- **`JCodesMore/ai-website-cloner-template`** 用于克隆网页，涉及第三方页面授权与内容真实性，
  仅建议学习其方法，不建议直接克隆他站上线。
- **`zarazhangrui/frontend-slides`** 的 `bold-template-pack/`（71 文件）是现成模板包；
  若要求「每片重新推导设计」，应只取 `SKILL.md` 的方法部分。

---

## 常见问题

**Q: 渲染出来的视频画面空白 / 只有底色？**
检查 Playwright 与 Chromium 是否装好：`npx playwright install chromium`。

**Q: 字幕不显示？**
本机无 libass，走 PNG overlay 降级路径。确认 Pillow 已装且 `build_subs.py` 正常执行。

**Q: 中文字体缺失？**
项目字体须**按授权自行获取**，不随本包分发。放到系统字体目录或项目内并指定路径。

**Q: ffmpeg 报找不到 DLL？**
`bin/` 下的 `avcodec-*.dll` 等必须与 `ffmpeg.exe` 同目录。

**Q: 配乐循环有爆音 / 断续？**
禁止简单平铺。用 `bgm_seamless.py` 的等功率交叉方案。

---

## 版本

- 快照日期：**2026-12-07**
- 主技能：56 文件，常驻 219 行
- 外部技能层：786 文件 / 11 来源 / 45 技能单元
