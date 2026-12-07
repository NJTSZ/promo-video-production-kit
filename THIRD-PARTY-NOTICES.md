# 第三方作品声明

本仓库的 `外部技能精简层/` 目录收录了以下上游项目的方法层（Markdown 文档与授权文件），
均已剥离素材、引擎与二进制，仅保留文本方法论。

所有作品版权归各自作者所有，按原授权条款分发。

| # | 目录 | 上游 | 授权 | 目录内授权文件 |
|---|---|---|---|---|
| 1 | `pbakaus-impeccable/` | https://github.com/pbakaus/impeccable | Apache-2.0 | `LICENSE`, `NOTICE.md` |
| 2 | `emilkowalski-skills/` | https://github.com/emilkowalski/skills | MIT © 2026 Emil Kowalski | `LICENSE` |
| 3 | `cathrynlavery-diagram-design/` | https://github.com/cathrynlavery/diagram-design | MIT © 2025 Cathryn Lavery | `LICENSE`, `THIRD_PARTY_LICENSES.md` |
| 4 | `Leonxlnx-taste-skill/` | https://github.com/Leonxlnx/taste-skill | MIT © 2026 Leonxlnx | `LICENSE` |
| 5 | `Nutlope-hallmark/` | https://github.com/Nutlope/hallmark | MIT © 2026 Hallmark contributors | `LICENSE` |
| 6 | `tt-a1i-archify/` | https://github.com/tt-a1i/archify | Apache-2.0 + MIT 双轨 | `LICENSE`, `LICENSE-MIT`, `NOTICE`, `THIRD_PARTY_NOTICES.md` |
| 7 | `nextlevelbuilder-ui-ux-pro-max-skill/` | https://github.com/nextlevelbuilder/ui-ux-pro-max-skill | MIT © 2024 Next Level Builder | `LICENSE` |
| 8 | `zarazhangrui-frontend-slides/` | https://github.com/zarazhangrui/frontend-slides | MIT © 2025 Zara Zhang | `LICENSE` |
| 9 | `VoltAgent-awesome-design-md/` | https://github.com/VoltAgent/awesome-design-md | MIT © 2026 VoltAgent | `LICENSE` |
| 10 | `JCodesMore-ai-website-cloner-template/` | https://github.com/JCodesMore/ai-website-cloner-template | MIT © 2025 JCodesMore | `LICENSE` |
| 11 | `anthropics-skills/` | https://github.com/anthropics/skills | Apache-2.0 | 各技能目录内 `LICENSE.txt` |

## 快照说明

以上均为 **2026-12-07** 主干快照，**未固定 commit**。
需要可复现的版本，请直接取上游仓库并自行 pin commit。

## 修改说明

本仓库对上列作品**仅做筛选与目录归类**，未修改任何文件内容。
若你在此基础上修改文件，按 Apache-2.0 第 4(b) 条，须在修改的文件中标注修改说明。

## 未包含的组件

以下组件**不在本仓库内**，仅提供上游指引：

| 组件 | 授权 | 上游 |
|---|---|---|
| EAC design world | AGPL-3.0-or-later | https://github.com/Ebony-Vinyl/EAC-design-world |
| ffmpeg / ffprobe | GPL 构建（含 `--enable-gpl --enable-libx264`） | https://ffmpeg.org/download.html |

**AGPL-3.0 提示**：分发 EAC 本体或其衍生作品须提供完整对应源代码、
保留 LICENSE 与 THIRD_PARTY_NOTICES、标注修改。
即使不打包、仅架成网络服务对外提供，也触发同等义务。

**GPL 提示**：内嵌 ffmpeg 二进制需提供对应源码的获取方式。
