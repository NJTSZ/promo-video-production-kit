# 宣传片制作整合包 · 资源清单与配置指南

> 用途：把一套"确定性 HTML 逐帧渲染 + ffmpeg 帧级装配"的宣传片制作环境复现给其他人。
> 快照日期：2026-12-07。文中体积、文件数、版本号均为实测值，非引用估算。

---

## 0. 打包原则：方法内嵌，重型资源给来源

整合包**只内嵌文本方法层**（技能文档、参考方法、授权文件），不内嵌任何二进制、依赖目录、素材与引擎。

原因有三：

1. **体积**：EAC 工作台实测 565.4MB（`vendor/` 308.5MB + `node_modules/` 100.2MB），外部技能素材层 79.84MB，内嵌毫无意义。
2. **授权**：EAC 为 AGPL-3.0，ffmpeg 为 GPL 构建，内嵌二进制会引入完整源码提供义务，直接给上游链接更稳妥。
3. **可维护**：链接上游可持续获得更新，快照会过期。

---

## 1. 包内直接包含

| 内容 | 体积 | 授权 | 说明 |
|---|---|---|---|
| `AI视频制作工具/` 主技能 | 456.1KB / 57 文件 | MIT（自有） | 常驻主文件 17.5KB，19 个参考文档按需读取 |
| `外部技能精简层/` | 9.8MB / 786 文件 | 见第 4 节 | 11 个外部来源的纯文本方法层，45 个技能单元 |
| `资源清单.md`（本文件） | — | — | 来源、版本、授权与配置步骤 |

外部技能精简层已**剥离素材与引擎**：原始库 89.59MB → 9.8MB，减少 **89.1%**。保留全部 Markdown 方法论文档与 **38 个授权文件**。

---

## 2. 需自行下载配置的资源

### 2.1 EAC 工作台（核心，必装）

| 项 | 值 |
|---|---|
| 名称 | EAC design world |
| 作用 | 模板库检索、可渲染模板、视觉模板选择页、逐帧渲染宿主 |
| 上游 | https://github.com/Ebony-Vinyl/EAC-design-world |
| 实测版本 | `0.6.0`（`package.json`） |
| 授权 | **AGPL-3.0-or-later** |
| Node 要求 | `>=22`（本机实测 v24.18.0） |
| 启动 | `node src/server.mjs`，入口 `http://127.0.0.1:4173/` |
| 服务方式 | 用户手动启动，脚本只探活与打印地址，不自动拉起 |

配置：

```powershell
git clone https://github.com/Ebony-Vinyl/EAC-design-world.git
cd EAC-design-world
npm install
node src/server.mjs
```

自检：`node scripts/doctor.mjs`、`node scripts/smoke.mjs`。

第三方组件见上游 `THIRD_PARTY_NOTICES.md`，其中 `vendor/mg-styles-15`（15 种动效风格）为 MIT，上游 https://github.com/Vincentwei1021/mg-styles-15 ，固定 commit `49052d80bfaf9fa8412cc9710530e5e95a3b8d8c`。

### 2.2 运行时

| 资源 | 实测版本 | 官方来源 | 配置要点 |
|---|---|---|---|
| Node.js | v24.18.0 | https://nodejs.org/ | 须 ≥22 以满足 EAC；本机用 TeleAgent 自带运行时 |
| npm | 11.16.0 | 随 Node | 安装 EAC 依赖 |
| Python | 3.12.13 | https://www.python.org/downloads/ | 帧合成、音频、字幕、质检脚本 |
| git | 本机未安装 | https://git-scm.com/ | 克隆上游仓库时需要 |

### 2.3 媒体工具链

| 资源 | 实测版本 | 来源 | 授权与注意 |
|---|---|---|---|
| ffmpeg / ffprobe | 7.1.git，gcc 14.2.0 (MSYS2) | https://ffmpeg.org/download.html （Windows 常用 https://www.gyan.dev/ffmpeg/builds/ 或 https://github.com/BtbN/FFmpeg-Builds ） | 本机构建含 `--enable-gpl --enable-libx264`，**属 GPL 构建**；建议只给下载链接，不内嵌二进制 |
| 编解码 | libx264、shared DLL | 随构建 | `bin/` 下的 `avcodec-61.dll` 等须与可执行文件同目录 |
| libass | **本机无** | — | 缺省时字幕走 PIL 透明 PNG + overlay 降级路径 |

ffmpeg/ffprobe 须加入 `PATH`。自检：`ffmpeg -version`、`ffprobe -version`。

### 2.4 Python 依赖

```powershell
pip install pillow==11.3.0 numpy==2.5.4 edge-tts==7.3.1 python-docx==1.2.0 python-pptx==1.0.2
```

| 包 | 实测版本 | 用途 |
|---|---|---|
| Pillow | 11.3.0 | 字幕 PNG、联络表、图像处理 |
| NumPy | 2.5.4 | 音频响度与数据处理 |
| edge-tts | 7.3.1 | 配音合成 |
| python-docx | 1.2.0 | 分镜与交付文档 |
| python-pptx | 1.0.2 | 演示稿类产出 |

来源均为 PyPI（https://pypi.org/ ）。

### 2.5 浏览器与渲染

| 资源 | 实测版本 | 来源 | 要点 |
|---|---|---|---|
| Playwright | 1.64.1 | https://playwright.dev/ （npm `playwright`） | **渲染硬依赖**；EAC `package.json` 声明 `^1.56.1`，本机实际 1.64.1 |
| Chromium / Edge / Chrome | 由 Playwright 管理或本机安装 | https://playwright.dev/docs/browsers | 浏览器统一由 Playwright 库管理，JS/Node 不直接创建子进程 |

本机解析方式：`NODE_PATH` 指向 `eac-design-world/node_modules`，且**仅 CommonJS 可用**——`import` 形式会报 `ERR_MODULE_NOT_FOUND`，因为 ESM 不读 `NODE_PATH`。复现时若改用 ESM，需改为正常本地依赖安装。

### 2.6 其他按需资源

| 资源 | 来源 | 说明 |
|---|---|---|
| 项目字体 | 按项目授权获取 | 须在本机真实存在；不随包分发 |
| 免版权素材 | Pixabay 等 | 见技能内 `references/stock-sources.md`，逐条登记来源与授权 |
| 配乐 | 真实曲目 | 循环片用稳定段截取 + 等功率交叉，禁止简单平铺 |

---

## 3. 本地保留、不随包分发

| 内容 | 体积 | 原因 |
|---|---|---|
| 外部技能素材/引擎层 | 79.84MB | 示例素材、图标、引擎二进制，方法论不需要 |
| EAC `vendor/`、`node_modules/` | 408.7MB | 由 `npm install` 与上游仓库还原 |
| 项目工程、成片、截图 | — | 含项目专属信息，技能目录一律不存 |

---

## 4. 授权与分发义务

### 4.1 自有部分

- `AI视频制作工具`：MIT，可自由分发。

### 4.2 外部技能（11 个来源）

| 来源 | 上游 | 授权 | 包内授权文件 |
|---|---|---|---|
| pbakaus/impeccable | https://github.com/pbakaus/impeccable | Apache-2.0 | `LICENSE`、`NOTICE.md` |
| emilkowalski/skills | https://github.com/emilkowalski/skills | MIT © 2026 Emil Kowalski | `LICENSE` |
| cathrynlavery/diagram-design | https://github.com/cathrynlavery/diagram-design | MIT © 2025 Cathryn Lavery | `LICENSE`、`THIRD_PARTY_LICENSES.md` |
| Leonxlnx/taste-skill | https://github.com/Leonxlnx/taste-skill | MIT © 2026 Leonxlnx | `LICENSE` |
| Nutlope/hallmark | https://github.com/Nutlope/hallmark | MIT © 2026 Hallmark contributors | `LICENSE` |
| tt-a1i/archify | https://github.com/tt-a1i/archify | Apache-2.0 + MIT 双轨 | `LICENSE`、`LICENSE-MIT`、`NOTICE`、`THIRD_PARTY_NOTICES.md` |
| nextlevelbuilder/ui-ux-pro-max-skill | https://github.com/nextlevelbuilder/ui-ux-pro-max-skill | MIT © 2024 Next Level Builder | `LICENSE` |
| zarazhangrui/frontend-slides | https://github.com/zarazhangrui/frontend-slides | MIT © 2025 Zara Zhang | `LICENSE` |
| VoltAgent/awesome-design-md | https://github.com/VoltAgent/awesome-design-md | MIT © 2026 VoltAgent | `LICENSE` |
| JCodesMore/ai-website-cloner-template | https://github.com/JCodesMore/ai-website-cloner-template | MIT © 2025 JCodesMore | `LICENSE`（注意默认分支为 `master`） |
| anthropics/skills（4 个技能） | https://github.com/anthropics/skills | Apache-2.0 | 各技能目录内 `LICENSE.txt` |

以上 11 个来源均为 **2026-12-07 主干快照**，未固定 commit；复现最新版请直接取上游。

### 4.3 分发时必须做到

1. **MIT**：保留原文 LICENSE 与版权声明，不得删除作者署名。已随各来源目录附带。
2. **Apache-2.0**：保留 LICENSE 与 NOTICE；**若修改了文件，须在文件中标注修改说明**。
3. **AGPL-3.0（EAC）**：分发 EAC 本体或其衍生作品须提供完整对应源码、保留 LICENSE 与 THIRD_PARTY_NOTICES、标注修改；**即使不打包、仅架成网络服务对外提供，也触发同等义务**。本整合包只给上游链接，不含 EAC 代码，因此不承担该义务；一旦你改为内嵌，就必须履行。
4. **GPL 构建的 ffmpeg**：内嵌二进制需提供对应源码获取方式。本包不内嵌。

### 4.4 内容口径提醒

- `VoltAgent/awesome-design-md` 是 100+ 品牌的 DESIGN.md 合集（218 文件、3.9MB），**不是可执行技能**。用作参考时注意：直接套用他人品牌风格会造成同质化，且部分品牌规范可能有独立使用限制。
- `JCodesMore/ai-website-cloner-template` 用于克隆网页，涉及第三方页面授权与内容真实性，仅建议学习其方法，不建议直接克隆他站上线。
- `zarazhangrui/frontend-slides` 的 `bold-template-pack/`（71 文件、1.6MB）为现成模板包；若你要求"每片重新推导设计"，应只取 SKILL.md 的方法部分。

---

## 5. 本次优化内容

### 5.1 自有技能（此前两轮已完成，本轮复核无回归）

- 常驻主文件 31,269 → **17,526B**（-44%），402 → 219 行。
- 重复常驻坑表下沉至 `references/pitfalls-full.md`（坑 1–70），正文只留索引。
- 新增 `references/motion-and-layout-craft.md`：动效七条、版式五条、双通道评估，并列出**明确不适用**的交互 UI 规则。
- 预备阶段集中问答：首次提问到最后一题答完之间禁止任何其他动作。
- 目录清洁：无 `__pycache__`、`.pyc`、日志、压缩包、项目产出物；脚本 29 个未改动。

### 5.2 外部技能（本轮新增）

| 优化动作 | 结果 |
|---|---|
| 去重 | impeccable 22 个等价副本只取 1 个；ui-ux-pro-max 的 `cli/assets/skills/` 重复副本不取 |
| 素材分离 | 89.59MB → 9.8MB，**减少 89.1%**，786 文件 |
| 授权补齐 | 补取 15 个上游 LICENSE/NOTICE，包内授权文件共 38 个 |
| 按需索引 | 建立 45 个技能单元索引，标注体积与用途，避免全量加载 |
| 适用性标注 | 标明与既有能力重叠项及不适用项，见第 6 节 |

---

## 6. 外部技能按需索引

**取用通则**：先读该技能的 `SKILL.md`，再按其内部指引读 `references/`；不要一次性加载整个目录。

### 高价值、与常见办公技能不重叠

| 单元 | 文本层体积 | 用途 |
|---|---|---|
| emilkowalski `animation-performance` | 13.7KB | 掉帧与渲染性能 |
| emilkowalski `review-animations` | 18.2KB | 动效审查十标准 |
| emilkowalski `choreograph` | 25.1KB | 多元素编排与错峰 |
| emilkowalski `emil-design-eng` | 27.6KB | 设计工程总纲 |
| pbakaus `impeccable` | 494.3KB | 设计审查、间距与层级方法论（确定性检测引擎不在文本层） |

### 与常见内置能力重叠，按需取方法即可

| 单元 | 体积 | 说明 |
|---|---|---|
| cathrynlavery `diagram-design` | 882.9KB | 与图表/信息图能力重叠 |
| tt-a1i `archify` | 829.6KB | 与架构图能力重叠；另含 4 个小技能 |
| nextlevelbuilder 7 个子技能 | 合计 468KB | 与 UI 设计、文档生成能力重叠 |
| zarazhangrui `frontend-slides` | 1,618.9KB | 与演示稿能力重叠，含模板包 |
| VoltAgent 品牌合集 | 3,997.9KB | 品牌参考，非技能 |

### 与视频制作无关，可不取

emilkowalski 的 `write-swift`(41.8KB)、`animate-expo`(34.2KB)、`fix-layout-shift`(26.2KB)、`mobile-native`(16.5KB)、`ask-sonner`(11.7KB)、`gestures`(9.2KB)。

### anthropics 官方 4 个补充

| 单元 | 体积 | 用途 |
|---|---|---|
| `algorithmic-art` | 30.4KB | 生成式图形 |
| `theme-factory` | 19.3KB | 主题体系 |
| `webapp-testing` | 14.9KB | Playwright 测试 |
| `brand-guidelines` | 13.3KB | 品牌一致性 |

---

## 7. 安装顺序与自检

```powershell
# 1. 运行时
node --version      # 须 >=22
python --version
ffmpeg -version
ffprobe -version

# 2. Python 依赖
pip install pillow numpy edge-tts python-docx python-pptx

# 3. EAC 工作台
git clone https://github.com/Ebony-Vinyl/EAC-design-world.git
cd EAC-design-world
npm install
node scripts/doctor.mjs

# 4. 启动工作台（保持窗口开启）
node src/server.mjs
# 浏览器打开 http://127.0.0.1:4173/

# 5. 技能自检
node scripts/toolcheck.mjs --ensure
```

交付前以技能内 `python scripts/preflight_check.py 成片.mp4 --expect <秒> --fps 30 --band 30` 做主预检。

---

## 8. 脱敏说明

本清单不含真实用户名、客户名、内部系统清单或项目内情；示例路径一律使用占位写法。分发前请再次确认包内无工程文件、成片、截图与项目专属视觉资产。

> AI生成
