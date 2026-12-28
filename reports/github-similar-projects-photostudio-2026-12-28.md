# GitHub 上与 PhotoStudio 相近的项目调研（2026-12-28）

> 数据来源：GitHub API（2026-12-28 抓取，星数为当日快照）· 回答：GitHub 上有哪些项目跟 PhotoStudio 相近？他们的亮点是什么？我们该学什么/差在哪？

## 0. 结论先行

- **与 PhotoStudio 最接近的「同一生态位」是 Agent/MCP 原生修图**：一类是「给 PS/Lightroom/ComfyUI 当遥控器」或生成/工具盒子（photoshop-mcp、lightroom-mcp/agent、comfyui-mcp、mcp-image、rawroom、MTools、dsh-image-gen）；另一类是编辑器内置 MCP（PhotoCraft、LucentEdit 等）。但**没有一个同时具备「真实图层画布 + 55 个 MCP 工具 + 可验证编辑（snapshot/diff/assert/rollback）+ 离线中文 OCR 改字/脱敏 + 配方批处理 + 极简 AI 模式 + 内置教程」**。这是 PhotoStudio 的独特组合。
- **单项最强的开源对手**（值得学）：
  - **PhotoCraft**（★86k，Rust）：净室重写 Photoshop——图层/蒙版/调整图层/图层样式/文字/矢量/画笔/**真 PSD**，离线原生。→ 我们最该学的是 **PSD 往返与图层样式**。
  - **ComfyUI**（★153k）/ SD WebUI（★166k）/ InvokeAI（★30k）/ **Kokon**（★584，本地 GPU 一句话改图）/ **IOPaint**（★23k）/ LaMa（★10k）：本地生成式编辑与 inpainting 生态。→ 学「本地模型直连 + inpaint/扩图」。
  - **Upscayl**（★55k）/ GFPGAN（★38k）/ CodeFormer（★18k）/ **rembg**（★26k）：本地超分/修复/抠图模型。→ 学「把成熟本地模型做成可选下载组件」。
  - **manga-image-translator**（★10.8k）：OCR → 翻译 → **原位擦除重绘文字**；**HivisionIDPhotos**（★22k）/ LiYing（★4.3k）：本地证件照/自动化写真。→ 直接对标我们的「智能改字」「证件照」配方。
  - **facet**（★473）：本地 9 维评分 + 选片 + 图库（MIT）。→ 对标我们的 `photo_pick_best`（6 维），可学评分维度与图库 UI。
  - **PhotoPrism**（★40.6k）/ **immich**（★125k）/ LibrePhotos（★8.3k）：自托管相册 + 本地 AI 管理。→ 学「本地 AI 管理」但不必做相册。
  - **RapidRAW**（★11.7k）/ darktable（★13.9k）/ RawTherapee（★4.4k）：开源 RAW 非破坏显影。→ RAW 是最大 parity 缺口，但建议后置。
  - **Graphite**（★28k，Rust）：2D 设计/艺术，节点化非破坏。→ 可借鉴节点式工作流/滤镜图。
  - **MTools**（★1.4k）：离线优先、Agent 友好的 160+ 工具桌面工具箱（含 MCP）。→ 学「离线优先 + Agent 友好」的定位表达。
- **我们的短板**：GitHub 关注度低（PhotoStudio ★5）、没有英文 UI/文档、PSD 仅 8-bit 普通图层、没有本地生成式模型、没有 Windows 实机验证。→ 结合差异化报告 v2：优先「智能改字/可验证报告/中文办公图配方/配方 2.0/批量+Windows」，并用「开源 + 可验证 + 本地 + 中文 + MCP」做传播。

---

## 1. 桌面 / 网页「PS 平替」与专业修图

| 项目 | 星数 | 语言 | 亮点 | 与 PhotoStudio 的关系 / 可借鉴 |
| --- | ---: | --- | --- | --- |
| **PhotoCraft**（storytold/photocraft） | ★86,459 | Rust | 净室重写 Photoshop：图层、蒙版、调整图层、图层样式、文字、矢量、画笔、**真 PSD 文件**；原生、离线、纯 Rust | 最强的开源「PS 平替」；我们学 **PSD 往返/图层样式**；差异：无 OCR/中文/可验证闭环；**有 MCP**（`photocraft-cli mcp --headless`，UI/CLI/控制通道/MCP 同源 500+ 命令，early alpha） |
| **Photopea**（photopea/photopea） | ★8,565 | — | 网页版 PS：零安装、PSD 兼容、图层/文字/滤镜 | 网页分发 + PSD 兼容的标杆；闭源（GitHub 仅社区） |
| **Graphite**（GraphiteEditor/Graphite） | ★28,423 | Rust | 2D 内容创作（矢量+栅格），节点化非破坏工作流 | 可借鉴「节点式编辑/非破坏」；无 Agent/OCR |
| **miniPaint**（viliusle/miniPaint） | ★3,541 | JS | 网页修图：图层、PSD、AI | 轻量网页路线；我们桌面优先 |
| **Krita**（KDE/krita） | ★11,086 | C++ | 绘画 + 插件生态；**Krita AI Diffusion**（★11,135）把 inpaint/outpaint/生成做进画布 | 学「编辑软件 + 本地 AI 插件」结合；我们可做本地模型端点 |
| **GIMP**（GNOME/gimp，主仓在 GitLab） | ★6,695（镜像） | C | 老牌开源修图，Script-Fu/Python 插件生态 | 插件/脚本生态值得学；体验重 |
| **RapidRAW**（CyberTimon/RapidRAW） | ★11,755 | Rust | GPU 加速、非破坏 RAW 编辑器（wgpu/Tauri） | RAW 方向标杆；我们暂不做 RAW |
| **darktable**（darktable-org/darktable） | ★13,862 | C | RAW 工作流；5.6 起本地 AI 主体蒙版/降噪/放大（opt-in） | 本地 AI opt-in 思路 |
| **RawTherapee** | ★4,365 | C++ | 跨平台 RAW 处理 | RAW parity 参照 |
| **ImageMagick** / **libvips** | ★18,172 / ★11,921 | C | CLI/库级批处理、格式支持、低内存 | 批处理/性能可借鉴；我们是画布+Agent |
| **ExifTool** / **ImageOptim** | ★5,494 / ★10,071 | Perl / — | 元数据读写/剥离、图像压缩优化 | 隐私脱敏要带 **EXIF/GPS/缩略图清理**（我们 v2 已列） |

## 2. AI 本地编辑 / 生成

| 项目 | 星数 | 语言 | 亮点 | 与 PhotoStudio 的关系 / 可借鉴 |
| --- | ---: | --- | --- | --- |
| **stable-diffusion-webui** | ★165,538 | Python | 本地生成/编辑事实标准，插件/模型生态 | 生态体量参照；我们不做模型竞赛 |
| **ComfyUI**（Comfy-Org/ComfyUI） | ★153,559 | Python | 节点式本地扩散工作流，API/后端 | 可作为我们的「本地生成式后端」；学工作流/API 化 |
| **Fooocus** | ★54,179 | Python | 开箱即用的本地生成 | 「一键安装」体验 |
| **InvokeAI** | ★29,518 | Python | 本地创作引擎（画布+图层+生成） | 图层+生成结合的先例 |
| **Krita AI Diffusion** | ★11,135 | Python | Krita 内 inpaint/outpaint/生成 | 编辑软件内嵌本地 AI |
| **IOPaint**（Sanster） | ★23,276 | Python | SOTA inpainting：去物/去人/修复，插件化 | 我们「离线生成式编辑」的现成后端候选 |
| **LaMa**（advimman/lama） | ★10,476 | Jupyter | 大掩码 inpainting 经典模型 | 可打包为可选本地模型 |
| **Kokon**（GabrieleLozupone/kokon） | ★584 | Rust | 「描述一句话，在自己 GPU 上改图」——Nano Banana / Generative Fill 的开源本地替代；Win/Mac/Linux 一键装 | 与我们 v2「本地模型直连」最像；我们优势：图层/PSD/MCP/可验证/中文 |
| **Upscayl** | ★55,126 | TS | 开源 AI 超分（本地、跨平台 GUI） | 超分组件候选/对标 |
| **GFPGAN** / **CodeFormer** | ★37,737 / ★18,308 | Python | 人脸修复/增强 | 可选本地修复组件 |
| **rembg** / **background-removal-js** / ComfyUI-RMBG | ★26,446 / ★7,413 / ★2,316 | Python/TS | 本地/浏览器抠图，模型可选 | 我们已有 remove_background（本地算法）；可接更强模型 |
| **manga-image-translator** | ★10,834 | Python | OCR → 翻译 → **原位擦除 + 重绘文字**（inpaint + 字体/排版） | **与我们「智能改字」最相关**：可借鉴其 OCR→检测→inpaint→重绘→字体匹配流水线 |
| **HivisionIDPhotos** | ★22,005 | Python | 轻量 AI 证件照（换底/排版/换装） | 对标我们「证件照」配方；可借鉴其排版规格 |
| **LiYing**（aoguai/LiYing） | ★4,271 | Python | 自动化照片后处理（证件照/写真流水线） | 自动化配方思路 |

## 3. 照片管理 / 选片 / 评分

| 项目 | 星数 | 语言 | 亮点 | 与 PhotoStudio 的关系 / 可借鉴 |
| --- | ---: | --- | --- | --- |
| **immich** | ★124,590 | TS | 自托管相册/视频，本地 ML（人脸、CLIP 搜索） | 本地 AI 管理标杆；不做相册 |
| **PhotoPrism** | ★40,585 | Go | AI 相册：标签、人脸、搜索 | 同上 |
| **LibrePhotos** | ★8,259 | TS | 自托管相册 + 人脸/场景 | 同上 |
| **facet**（ncoevoet/facet） | ★473 | Python | **本地 9 维评分 + 选片 + 图库**（美学/人脸清晰度等，无云无账号，MIT） | 直接对标 `photo_pick_best`（我们 6 维 + dHash 分组 + 离线）；可学评分维度/图库筛选/9 维报告 |
| **digiKam** | ★813（镜像） | C++ | 本地照片管理 + 人脸 | 管理向 |

## 4. MCP / Agent 原生（与我们同一生态位）

| 项目 | 星数 | 语言 | 亮点 | 与 PhotoStudio 的差异 / 可借鉴 |
| --- | ---: | --- | --- | --- |
| **photoshop-mcp**（alisaitteke） | ★1,256 | TS | **132 个工具**（115 原子 + 17 一步配方）控制 Photoshop（Cursor/Claude/自定义 LLM） | 遥控 PS；需装 PS。我们自带画布/离线/可验证/中文 |
| **photoshop-python-api-mcp-server**（loonghao） | ★369 | Python | 通过 photoshop-python-api 控制 PS | 同上 |
| **lightroom-mcp**（Automaat） | ★323 | Lua | Lightroom Classic MCP（调色/蒙版/导出） | 遥控 LR；我们无 RAW |
| **lightroom-agent**（fadedDexofan） | ★15 | Lua | LrC 里选片/调色/蒙版/导出，**在 Lightroom 渲染结果上验证** | 「验证」思路相近；仅 Lightroom 生态 |
| **comfyui-mcp**（artokun） | ★1,051 | TS | **local-first、agent-native** 的 ComfyUI 控制面（MCP + 侧栏 agent） | 定位表达可学（local-first, agent-native）；它是生成不是修图 |
| **mcp-image**（shinpr） | ★217 | TS | 图像生成/编辑 MCP（自动 prompt 优化/质量检查） | 生成向 MCP |
| **LucentEdit** | ★67 | HTML | 轻量开源 PS+Illustrator 替代，**内置 MCP server** | 编辑器+MCP 结合 |
| **slojka** | ★63 | TS | AI-first 图形编辑器（WebGL2、SAM 2.1、Claude Code） | AI-first 编辑器 |
| **rawroom**（lostsh） | ★1 | Go | 面向 AI agent 的离线 RAW/JPEG 编辑器：JSON CLI + MCP 单二进制 | 单二进制 CLI+MCP 思路；无 GUI/图层/OCR |
| **MTools**（HG-ha） | ★1,415 | Python | **离线优先、Agent 友好**的桌面工具箱：160+ 图像/视频/音频工具 + MCP | 定位（offline-first, agent-friendly）值得学；工具盒子非图层编辑器 |
| **dsh-image-gen**（shanliuling） | ★2,242 | TS | DSH 插件：对话内生成/编辑/对比图像，500+ 提示词、多模型、ComfyUI | 可做「PhotoStudio 的 DSH/Claude/Codex Skills 包」对标 |
| **PhotoStudio**（sungwsx/photostudio，本项目） | ★5 | JS | **55 个 `photo_*` MCP 工具 + 39 in-app 工具**；真实图层画布；**可验证编辑（snapshot/diff/assert/rollback）**；离线中文 OCR 改字/脱敏；25 滤镜；选片；配方/批处理；极简 AI 模式；9 节教程；自动更新；MIT | 独特组合；缺关注度/英文/RAW/本地生成式/Windows 实机 |

---

## 5. 差异与空白（我们 vs 这些项目）

**没有一个项目同时做到**：
1. 真实分层画布（图层/蒙版/调整图层/滤镜调整图层）+ **可验证编辑**（snapshot/diff/assert/rollback）；
2. **55 个 MCP 工具 + 39 个 in-app AI 工具**（stdio + loopback HTTP）；
3. **离线中文 OCR 改字/隐私打码** + 中文界面/教程；
4. 配方/批处理（`.psrecipe` + `--batch`）+ 极简 AI 自然语言模式；
5. 无遥测、无账号、渲染层 `connect-src 'none'`。

**最值得借鉴的 6 件事**
1. **PhotoCraft**：PSD 往返与图层样式（我们 PSD 仅 8-bit 普通图层、组展平、文字转栅格）——逐步补「保留组/文字/蒙版」，是开源 PS 平替的硬通货。
2. **manga-image-translator / HivisionIDPhotos**：把「OCR→检测→擦除→重绘→字体匹配」和「证件照排版」做成标准流水线 → 对应我们 P0「智能改字/锁版式改稿」与「证件照配方」。
3. **facet**：9 维评分 + 图库筛选 UI → 升级我们的 `photo_pick_best`（选片→交付闭环）。
4. **Kokon / IOPaint / ComfyUI / Krita AI Diffusion**：本地生成式编辑（inpaint/扩图/超分）做成可选本地后端 → 我们 P1「本地模型直连」。
5. **MTools / comfyui-mcp / dsh-image-gen**：「离线优先、Agent 友好、local-first」的定位表达 + 插件/技能包 → 我们做 Agent Skills 包与英文 README。
6. **lightroom-agent**：「在渲染结果上验证」→ 我们已更彻底（assert/diff/rollback），把它产品化成「修改报告」。

**我们该补的 parity 项**：英文 UI/文档（GitHub 开源受众）、Windows 实机验证与 CI、PSD 往返增强、本地生成式模型（可选下载/外部端点）、评分维度/选片图库（可选）。

---

## 6. 参考（GitHub 仓库）

- 桌面/网页修图：<https://github.com/storytold/photocraft> · <https://github.com/photopea/photopea> · <https://github.com/GraphiteEditor/Graphite> · <https://github.com/viliusle/miniPaint> · <https://github.com/KDE/krita> · <https://github.com/Acly/krita-ai-diffusion> · <https://github.com/CyberTimon/RapidRAW> · <https://github.com/darktable-org/darktable> · <https://github.com/RawTherapee/RawTherapee> · <https://github.com/ImageMagick/ImageMagick> · <https://github.com/libvips/libvips> · <https://github.com/exiftool/exiftool> · <https://github.com/ImageOptim/ImageOptim>
- AI 本地编辑/生成：<https://github.com/Comfy-Org/ComfyUI> · <https://github.com/AUTOMATIC1111/stable-diffusion-webui> · <https://github.com/lllyasviel/Fooocus> · <https://github.com/invoke-ai/InvokeAI> · <https://github.com/Sanster/IOPaint> · <https://github.com/advimman/lama> · <https://github.com/GabrieleLozupone/kokon> · <https://github.com/upscayl/upscayl> · <https://github.com/TencentARC/GFPGAN> · <https://github.com/sczhou/CodeFormer> · <https://github.com/danielgatis/rembg> · <https://github.com/imgly/background-removal-js> · <https://github.com/zyddnys/manga-image-translator> · <https://github.com/Zeyi-Lin/HivisionIDPhotos> · <https://github.com/aoguai/LiYing>
- 照片管理/选片：<https://github.com/immich-app/immich> · <https://github.com/photoprism/photoprism> · <https://github.com/LibrePhotos/librephotos> · <https://github.com/ncoevoet/facet>
- MCP/Agent 原生：<https://github.com/alisaitteke/photoshop-mcp> · <https://github.com/loonghao/photoshop-python-api-mcp-server> · <https://github.com/Automaat/lightroom-mcp> · <https://github.com/fadedDexofan/lightroom-agent> · <https://github.com/artokun/comfyui-mcp> · <https://github.com/shinpr/mcp-image> · <https://github.com/Tanvir-Chowdhury/LucentEdit> · <https://github.com/HelpFreedom/slojka> · <https://github.com/lostsh/rawroom> · <https://github.com/HG-ha/MTools> · <https://github.com/shanliuling/dsh-image-gen> · <https://github.com/sungwsx/photostudio>

---

## 7. 勘误（2026-12-28 交叉核对后修订）

- PhotoCraft 并非「无 MCP/Agent」：其 README 明确提供 MCP server（`photocraft-cli mcp --headless`）、CLI 与 loopback 控制通道，与 UI 共用 500+ 命令；已改正第 0 节与第 1 节表格。
- photoshop-mcp 工具数按 README 现为 **132 个**（115 原子 + 17 一步配方），原文「118 个」为旧数，已改正。
