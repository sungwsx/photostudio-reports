---
title: "PhotoStudio GitHub 同类项目调研"
subtitle: "2026 开源修图生态版图、项目亮点与可借鉴机制"
date: "数据快照：2026-12-28 14:00 UTC · 北京时间 22:00"
lang: zh-CN
---

::: {.hero}
## 核心判断：本地 + MCP 已经成为门槛，不是护城河

2026 年，开源修图生态在三个月内完成了两次跃迁：**PhotoCraft / LightCraft** 把“纯 Rust、Photoshop/Lightroom 级引擎、UI/CLI/MCP 同源”推到大众视野；**RAWmakase / RapidRAW / darktable 5.8** 把 RAW、本地 AI 与 Agent 控制合进成熟工作流；**Kokon / Scumble / pedit / AfterFrame** 又把“本地生成式编辑、图层化结果、可回看与可验证”做成新标配。

PhotoStudio 的机会不在追平 Photoshop 的功能数量，而在坐实一个尚未被同时覆盖的组合：**中文办公图 + 离线 OCR 原位改字/脱敏 + 可验证 Agent 编辑 + 配方/批处理 + 内置教程**。

::: {.metric-grid}
::: {.metric}
**40+**

核验的 GitHub 仓库
:::

::: {.metric}
**5 层**

编辑器 / RAW / AI / Agent / 图库
:::

::: {.metric}
**16 个**

直接竞争项目深挖
:::

::: {.metric}
**10 项**

建议借鉴的产品机制
:::
:::
:::

## 0. 结论先行

1. **“开源 Photoshop”叙事已经被占位。** [PhotoCraft](https://github.com/storytold/photocraft) 以 86,459★、纯 Rust、真实 PSD/PSB、500+ 统一命令和 MCP/CLI 成为声量最大的项目；[Compositor](https://github.com/robbietilton/Compositor)（19,484★）与 [LucentEdit](https://github.com/Tanvir-Chowdhury/LucentEdit) 也分别占住 macOS 原生和 PSD/AI 矢量编辑。PhotoStudio 不宜正面拼全量 Photoshop parity。
2. **“开源 Lightroom / RAW”同样拥挤。** [LightCraft](https://github.com/storytold/lightcraft)（17,381★）、[RapidRAW](https://github.com/CyberTimon/RapidRAW)（11,755★）、[RAWmakase](https://github.com/pch/rawmakase)（1,876★）和 [darktable 5.8](https://github.com/darktable-org/darktable/releases/tag/release-5.8.0) 已形成“RAW 显影 + 图库 + 本地 AI + MCP/CLI”的完整阵营。没有 RAW/色彩科学积累的 PhotoStudio 更适合做桥接，而不是重造。
3. **“本地 + MCP”已不再稀缺。** PhotoCraft、LightCraft、darktable 5.8、RAWmakase、AfterFrame、Kokon、Scumble、pedit、FormVis、Compositor、LucentEdit 都提供或内置 MCP；MCP 工具数量从 8 个到 137 个不等。下一阶段的差异是 **Agent 能否看懂、验证、撤销、审计并把结果交付**。
4. **“可验证编辑”仍有窗口，但窗口正在缩小。** PhotoStudio 的 `snapshot / inspect / assert / diff / rollback` 很扎实；[pedit](https://github.com/metiutek/editorimage-ai) 已有 `preview / analyze_image / review_image / compare_versions / restore_snapshot`，[PhotoAgent](https://github.com/mdyao/PhotoAgent) 把“感知—规划—执行—评估—接受/回退”做成正式闭环，[Koma](https://github.com/nichochar/koma) 则把“Drafts Only / 暂停访问 / 原始字节归档”做成了权限模型。PhotoStudio 应尽快把能力做成用户可见、可导出的 **修改证据包**。
5. **AI 选片已是红海。** [facet](https://github.com/ncoevoet/facet)（473★）、[PixCull](https://github.com/ChrisChen667788/pixcull)（139★）与 [Pelli-Instant](https://github.com/Synapsr/Pelli-Instant)（39★）已经在逐脸闭眼、运动模糊、曝光偏差、连拍去重、序列保护、个人风格学习和 XMP/IPTC 上走得更深。PhotoStudio 当前 2–30 张六维评分可保留，但 2.0 必须从“挑一张”升级成“可解释的专业选片工作流”。
6. **中文办公图仍是最清晰的楔子。** [AfterFrame](https://github.com/YIWANG3/AfterFrame) 已支持中英文端侧 OCR 与搜索，但未形成“锁版式原位改字 + 隐私脱敏 + 电商合规 + 批量交付”的闭环；Kokon/Scumble 强在生成式，PhotoCraft/LightCraft 强在通用编辑与 RAW。PhotoStudio 最该守住的是 **中文内容生产与可验证交付**，而不是“什么图都能修”的宽泛定位。

## 1. 调研方法与口径

- **数据快照：** 2026-12-28 14:00 UTC（北京时间 22:00）。star、fork、release 版本和最近提交时间均可能继续变化。
- **数据来源：** GitHub REST API、各项目官方 README、Release notes、许可证文件与项目文档；核心项目另行核对 README 与 Release 的相互一致性。
- **核实边界：** 本报告是生态与产品调研，**没有逐个下载二进制做性能/稳定性实测**。除特别说明外，功能描述属于官方 README/Release 声明；成熟度判断综合版本号、alpha/beta 标识、开放 issue、发布时间、社区验证和实现边界。
- **纳入原则：** 优先纳入有公开源码、与 PhotoStudio 在编辑/RAW/AI/Agent/选片中有真实重叠的项目；闭源项目、仅 issue tracker、awesome-list、纯模型权重页不作为“开源编辑器”列入。
- **热度警示：** 2026 年出现多个三个月内数万 star、由自动化与社区高频提交推动的新项目。star 是市场信号，**不是成熟度或代码质量证明**。本报告会把“高热度”和“是否适合生产”分开看。
- **许可证警示：** 代码许可证与模型权重许可证是两件事。AGPL/GPL/CeCILL/非商业许可项目可以研究设计与接口，但不能直接复制代码进 MIT 产品；默认模型若是 Research/非商业许可，应用“开源”也不等于生成结果可商用。

## 2. PhotoStudio v1.3.1 当前基线

PhotoStudio 仓库为 [`sungwsx/photostudio`](https://github.com/sungwsx/photostudio)，快照为 **MIT、5★、0 fork**，最新版本 **v1.3.1**。它的功能密度已经明显高于体量，但成熟度与社区声量仍处于早期。

| 维度 | 当前能力 | 相对优势 | 相对短板 |
|---|---|---|---|
| 产品形态 | Electron + 原生 HTML/CSS/JS；macOS/Windows x64 | 中文优先、低门槛、离线运行；安装包不要求 Node | Windows 为交叉构建、未实机验证；macOS 为 x64/Rosetta；尚无 Linux |
| 编辑引擎 | 图层、选区、画笔、文字、形状、调整、蒙版、组、40 步历史 | 真实可编辑文档；非破坏调整层；双界面（极简/全功能） | 无通道、路径、Camera Raw、生成式填充；PSD 组会展平、文字会栅格化、蒙版/样式不往返 |
| Agent / MCP | 55 个 `photo_*` MCP；stdio + loopback HTTP；39 个内置 AI 工具 | GUI、内置助手与 MCP 共用画布；中文接入向导；破坏性操作审批 | 缺少成熟的参数 introspection、按需工具发现、可见任务队列与统一“操作审计”导出 |
| 可验证编辑 | `snapshot / inspect / assert / diff / restore`；断言失败可回滚；bbox/文字样式 | 同类中少见；可直接服务“验过才算好” | 仍偏工具返回层，缺少一键证据包、区域/OCR diff 可视化、输入/输出哈希、模型与配方来源 |
| 中文办公图 | 离线 OCR（chi_sim+eng）、原位改字、隐私打码；主体/背景；配方批处理 | 最清晰的差异化组合；贴合中文 UI、文档、电商、脱敏 | OCR 对手写/复杂背景弱；缺锁版式编辑、电商合规规则包、OCR 多候选审校 |
| 照片处理 | 2–30 张六维本地评分 + Magpie 精排；连拍去重 | 离线可降级；一键保留/另存/打开 | 缺逐脸闭眼、曝光 stops、运动模糊、包围/HDR 序列保护、个人风格学习、XMP/IPTC |
| 本地智能 | 25 款离线滤镜；滤镜调整层；本地主体选择/抠图 | 完全离线、可测试、结果可撤销 | 无本地生成式 inpainting/outpaint；主体选择偏边框泛洪而非神经抠图 |
| 工作流 | 6 个场景模板、`.psrecipe`、`--batch`；9 节离线教程；自动更新 | 能形成“学—做—批量—交付”闭环 | 配方版本化、失败报告、模板分享、学习评估反馈尚未闭环 |

> **定位判断：** PhotoStudio 当前不是“开源 Photoshop 的完整替代”，而是一台 **中文优先、本地优先、Agent 可调、结果可验证的办公/内容图像工作台**。这个定位比“全能修图软件”更可防守。

## 3. 2026 年 GitHub 修图生态的五层结构

| 层级 | 代表项目 | 解决的问题 | 与 PhotoStudio 的关系 |
|---|---|---|---|
| A. 通用桌面编辑器 / Photoshop 替代 | PhotoCraft、LightCraft、Compositor、LucentEdit、PhotoPane、GIMP、Krita | 图层、蒙版、文字、矢量、PSD、精修与设计 | **正面竞争**；功能和专业深度显著领先，但多数未覆盖中文办公图闭环 |
| B. RAW 暗房 / 图库 / DAM | RAWmakase、RapidRAW、darktable、RawTherapee、RawLab、FormLit、AfterFrame、Immich、PhotoPrism | RAW 解码、色彩科学、目录、选片、搜索、批量 | **能力互补或跨界竞争**；PhotoStudio 可桥接，不宜重造 RAW 引擎 |
| C. 本地生成式 AI | Kokon、Scumble、FormVis、ComfyUI、InvokeAI、Krita AI Diffusion、IOPaint | 局部重绘、扩图、替换、消除、放大、分层生成 | **潜在替代**；最好作为可选后端集成，而不是自建节点引擎 |
| D. Agent / MCP / CLI / 验证 | pedit、rawroom、Photoshop MCP、lightroom-agent、Koma、PhotoAgent、PhotoCraft/LightCraft/darktable 内置 MCP | 让 Agent 可操作、可看、可测、可撤销、可审计 | **PhotoStudio 主战场**；竞争从“工具有多少”转向“闭环质量” |
| E. AI 选片与图像质量评估 | facet、PixCull、Pelli-Instant、SuperPicky、IQA-PyTorch | 审美/技术评分、闭眼、模糊、连拍、序列、风格学习 | **直接竞争选片入口**；PhotoStudio 的六维评分需要升级 |

## 4. 最值得关注的直接项目

### 4.1 PhotoCraft：声量最大的“开源 Photoshop”

<span class="pill orange">86,459★</span> <span class="pill">v0.24.6</span> <span class="pill green">MIT OR Apache-2.0</span> <span class="pill red">early alpha</span>

[storytold/photocraft](https://github.com/storytold/photocraft) 是当前最直接的“开源 Photoshop”参照。README 展示的能力面包括：纯 Rust、wgpu GPU 合成器、19 种调整层、图层样式、文字、矢量、72 项工具、PSD/PSB、OpenRaster/XCF/KRA/PDN 等格式、500+ 命令、MCP/CLI/JSON 控制通道、WebAssembly，以及 1,700+ 测试。官方称 PSD 测试集中有 **307/309** 个文件在重存后渲染一致。

**亮点：**

- **架构值得抄：** 每个菜单、工具和对话框都映射到统一 command registry；GUI、CLI、JSON 控制通道和 MCP 调同一套命令，不是给 Agent 另做一套“阉割 API”。
- **PSD 保真度是硬壁垒：** 真实 PSD/PSB 的图层、蒙版、调整层、文字、矢量与图层效果往返，远强于 PhotoStudio 当前“普通图层、组展平、文字栅格化”。
- **工程验证强：** 1,700+ 测试、CPU/GPU 合成器互证、真实 PSD 语料和 Photoshop 合并图 oracle，说明它不只是“功能清单”。

**边界：** 官方明确标注 **early alpha**，承认尚不是日常专业工作的 Photoshop 替代，最大短板正是 AI/生成式、排版深度与插件兼容。它证明“Agent-ready Photoshop”极受关注，但高 star 不等于生产成熟。

**对 PhotoStudio 的启示：** 不必复制其 72 项工具，但应学习其 **统一命令目录、命令自描述、UI/CLI/MCP 同源、真实文件语料测试**。

### 4.2 LightCraft：把 RAW、非破坏与 Agent 控制做成同一条管线

<span class="pill orange">17,381★</span> <span class="pill">v0.24.0</span> <span class="pill green">MIT OR Apache-2.0</span> <span class="pill red">alpha</span>

[storytold/lightcraft](https://github.com/storytold/lightcraft) 是 Lightroom 路线的开源新物种：纯 Rust、原生 macOS/Windows/Linux 与 WebAssembly，支持多品牌 RAW、32-bit float、宽色域、GPU/CPU 一致管线、照片库、选片、蒙版、调色、联系表、打印布局与幻灯片。其 README 强调：每个菜单项、滑杆、笔刷、裁剪手柄和按键都是稳定命令，UI、键盘、CLI、JSON-lines 和 MCP 共用同一入口；Agent 动作同样进入 Undo。

**亮点：**

- **RAW/色彩科学纵深：** 自有 RAW 解码、Rec.2020 线性工作空间、GPU/CPU 结果对齐、批量导出与相机配置。
- **Agent 可操作“真实界面”：** 不仅提供 headless CLI，还通过 loopback control channel 让 Agent 读控件、指针操作、截图、看结果；所有控件可按名寻址。
- **工程与产品一体化：** 联系表、打印布局、幻灯片、图库、RAW 与 MCP 同源，覆盖从拍摄到交付的链路。

**边界：** 官方同样标注 alpha；Subject/Sky 仍是经典启发式，Object/Describe 才依赖可选 SAM 3 模型，RAW 色彩校准覆盖仍有限。它不是“全自动 AI Lightroom”。

**对 PhotoStudio 的启示：** “每个动作都是命令”比“有 55 个 MCP 工具”更根本；PhotoStudio 应审查是否所有 UI 操作都可由 MCP 精确复现，并让 Agent 的动作与用户共用撤销栈。

### 4.3 RAWmakase：扩展、批处理和服务化做得最完整

<span class="pill orange">1,876★</span> <span class="pill">v0.15.0</span> <span class="pill green">MIT</span> <span class="pill red">early software</span>

[pch/rawmakase](https://github.com/pch/rawmakase) 是 Rust 写的跨平台非破坏 RAW 显影器，支持 RAW/JPEG/TIFF/WebP/AVIF/HEIC/JPEG XL、HDR、胶片负片转换与除尘、Lightroom 目录导入、本地 AI 蒙版/降噪/超分、MCP、CLI，以及无 GUI 的 HTTP render server 与 stdin worker。

**亮点：**

- **扩展架构：** 扩展 SDK 可以增加命令、面板、控制适配器、蒙版生成器、修复生成器和照片来源；MIDI、MCP、AI Masks 都是可插拔扩展。
- **批处理服务化：** `rawmakase-cli serve` 接收 JSON 渲染任务，`worker` 支持队列、内存预留、取消、目录白名单和 S3 兼容输入输出。
- **真正的 RAW 工作流：** 目录、评分、旗标、颜色标签、XMP/DCP/LUT、Lightroom `.lrcat` 导入和 HDR 导出形成完整链路。

**边界：** 0.x 阶段，渲染结果可能随版本改变，作者明确建议保留成品导出；无 Photoshop 式图层/文字/OCR；AI Remove/Replace 依赖自己的 API key。

**对 PhotoStudio 的启示：** PhotoStudio 的 `--batch` 不应停留在“跑一批配方”，而要升级为 **可观测队列 + 失败报告 + 断点续跑 + 可取消任务 + 服务化接口**。

### 4.4 RapidRAW：性能、跨端与功能扩张的速度样本

<span class="pill orange">11,755★</span> <span class="pill">v1.7.5</span> <span class="pill red">AGPL-3.0</span>

[CyberTimon/RapidRAW](https://github.com/CyberTimon/RapidRAW) 是 Tauri + React + Rust + wgpu 的 Lightroom 替代品，覆盖 Windows、macOS、Linux 与 Android。近两个月 Release 记录显示它高速加入图库、快照、连拍淘汰、AI 降噪、AI 蒙版、对象移除、HDR、焦点堆叠、视频编辑、目录导入与双向前端同步。

**亮点：**

- **GPU 原生体验：** RAW 解码、降噪、蒙版、融合与导出围绕 GPU 性能设计，更新节奏极快。
- **从 RAW 扩展到照片工作台：** 图库、智能相册、重复项、编辑历史、视频、拼接、HDR、AI 工具都已进入同一产品。
- **跨平台覆盖：** 桌面三平台之外还有 Android，明显强于 PhotoStudio 当前 macOS/Windows 交叉构建。

**边界：** AGPL-3.0，不适合直接复制代码进 MIT 产品；功能膨胀很快，也需要以实际稳定性验证；没有 PhotoStudio 的中文 OCR/办公配方定位。

**对 PhotoStudio 的启示：** 不要比功能列表，但应重视 **启动/渲染性能、跨平台真实测试、导出可靠性**；AI 功能应围绕明确工作流，而不是追逐每个新模型。

### 4.5 darktable 5.8：成熟 RAW 引擎正式接入 MCP

<span class="pill orange">13,862★</span> <span class="pill">5.8.0</span> <span class="pill red">GPL-3.0</span>

[darktable 5.8.0](https://github.com/darktable-org/darktable/releases/tag/release-5.8.0) 在 2026-12-21 发布。Release notes 明确写明：新增 **`darktable-mcp`**，作为 `darktable-cli` 的无界面兄弟，让 AI Agent 通过 MCP 驱动 RAW 管线：列出模块并检查参数 schema、按模块栈显影并返回预览或分通道统计、读取历史/样式/元数据；参数按名称 introspection，修改发生在临时副本，原图不动。

**亮点：**

- **成熟度最高：** 十几年 RAW 显影、色彩科学、胶片模拟、HDR 包围对齐和统一蒙版积累。
- **MCP 设计成熟：** 不是把几十个“宏”硬塞给模型，而是暴露参数 schema、预览与统计，让 Agent 能理解与测量。
- **原图安全：** 临时副本渲染、只读历史和元数据，天然适合受控自动化。

**对 PhotoStudio 的启示：** “能调用”不够，关键是 **工具自描述、参数范围、渲染预览、统计反馈、临时副本与可回滚**。这比单纯增加工具数更有价值。

### 4.6 AfterFrame：图库、中文 OCR、选片与双向选择桥

<span class="pill orange">345★</span> <span class="pill">v0.5.31</span> <span class="pill green">MIT</span>

[YIWANG3/AfterFrame](https://github.com/YIWANG3/AfterFrame) 是 Mac/Windows 的本地优先照片工作台：LibRaw 支持 1,200+ 相机，38 类 RAW、JPEG/HEIC/TIFF/PSD/JPEG XL、视频；端侧人脸/宠物/场景/OCR/CLIP 语义搜索；图库、评分、旗标、集合、统计、LUT、文字/贴纸/边框/拼图；内置 **41 个 MCP 工具**。

**亮点：**

- **双向选区桥：** 用户在 App 里选图，然后对 Agent 说“these”；Agent 的筛选结果也会在画廊中高亮并滚动定位。
- **可见、可取消的后台任务：** Agent 启动的导入、标注、重绘等任务进入与用户相同的活动栏，显示进度并可取消。
- **端侧中文能力：** macOS 用 Apple Vision、Windows 用 RapidOCR 识别中英文；可选本地 CLIP 中文模型做语义搜索。

**边界：** 偏图库与轻编辑，不是完整分层 Photoshop；部分 AI 手写字/重绘需要 BYOK 云模型；规模与稳定性仍待长期验证。

**对 PhotoStudio 的启示：** 这是最值得直接借鉴的交互模式之一：**选中对象即上下文、Agent 任务可见可停、结果回写到用户正在看的位置**。

### 4.7 Kokon：一键本地生成式修图的最佳产品化样本

<span class="pill orange">584★</span> <span class="pill">v0.14.0</span> <span class="pill red">AGPL-3.0</span> <span class="pill orange">模型许可注意</span>

[GabrieleLozupone/kokon](https://github.com/GabrieleLozupone/kokon) 面向“本地 Nano Banana 替代”：一键安装并下载 Qwen-Image 2.1，支持 Remove / Replace / Add / Expand / Relight / Restyle、局部涂选、Prompt+、LoRA、HEIC/HDR、放大、版本树、Layers lab 拆层并导出 PSD、8 个 MCP 工具、本地 HTTP API、手机浏览器远程与 Docker。

**亮点：**

- **本地模型体验完整：** 用户不需要装 Python、配节点图；安装器按显存选 preset，模型自动下载校验。
- **生成式结果有 provenance：** 文件 metadata + TrustMark 隐形水印标记 AI 生成；MCP 返回 seed、尺寸、生成元数据。
- **产品边界清楚：** 专做“描述修改照片”，不试图同时成为 Photoshop；因此体验非常聚焦。

**边界：** 代码 AGPL-3.0；默认 Qwen-Image 2.1 模型许可限制非商业用途；需要 6–16GB+ 显存，macOS/Linux 仍标 beta；无 OCR、办公版式、断言/回滚和完整图层编辑。

**对 PhotoStudio 的启示：** 如果要加本地生成式，应优先做 **可选模型后端 + 能力检测 + 显存/许可提示 + 输出元数据**，而不是自己重造节点系统。

### 4.8 Scumble：把每次 AI 结果变成独立图层

<span class="pill orange">202★</span> <span class="pill">v0.1.65</span> <span class="pill green">MIT（旧版本 GPL）</span>

[scumble-app/scumble](https://github.com/scumble-app/scumble) 是 AI-native 桌面编辑器：用户框选区域并输入提示，结果作为独立图层返回，自动颜色匹配、边缘融合，支持最多 8 个候选、蒙版、混合、滤镜、PSD/OpenRaster 导出、GPU 滤镜层与 **137 个 MCP 工具**。后端可选自己的 ComfyUI、Comfy Cloud，或 FLUX/GPT Image/Nano Banana/Seedream/Qwen 等 API key。

**亮点：**

- **AI 结果图层化：** 每次生成是独立图层，匹配可调、可蒙版、可擦除、可继续叠加，符合专业用户预期。
- **模型后端开放：** 本地 ComfyUI、租用云 ComfyUI、直接 API key 三种路径并存。
- **Agent 同源：** 每个功能都是命令并暴露 MCP，Agent 与用户共用窗口和 Undo。

**边界：** 0.1.x；Windows 为主，macOS 仅 Apple Silicon，Linux 早期构建；不是完全离线开箱即用；旧版本（≤0.1.62）是 GPL-3.0，当前转为 MIT，需留意版本历史。

**对 PhotoStudio 的启示：** “局部生成”应默认产出新图层/蒙版并保留候选，不要直接覆盖像素；模型后端要可替换。

### 4.9 pedit：最接近 PhotoStudio“可验证编辑”的 Agent 编辑器

<span class="pill orange">20★</span> <span class="pill green">MIT</span> <span class="pill">源码直跑</span>

[metiutek/editorimage-ai](https://github.com/metiutek/editorimage-ai)（pedit）是 MIT 开源 AI 图层面板，README 当前列出 **83 个 MCP 工具**，鼠标操作、内置助手与 MCP 调同一套操作；支持图层/组/裁剪蒙版/27 种混合模式/滤镜/克隆/像素画、生成填充/扩图/抠图、ComfyUI 或 BYOK 云模型。

**亮点：**

- **Agent 自检闭环：** `preview` 返回真实渲染图，`analyze_image` 测量曝光/高光/偏色/锐度，`review_image` 找文字裁切、越界、过曝、放大痕迹并给出修复工具。
- **版本与原子批处理：** `snapshot / compare_versions / restore_snapshot`；`batch` 把一组编辑作为原子调用并共享一个 Undo；导出前 `ask_user` 审批。
- **记忆与可复现：** 文档是 JSON，预览与导出是同一纯函数；偏好写入本地 memory；每轮编辑有日志。

**边界：** 项目年轻（20★），无 PSD 读写/CMYK/16-bit；依赖外部模型或 ComfyUI；它的“视觉自检”与 PhotoStudio 的“断言/回滚”是不同但互补的路线。

**对 PhotoStudio 的启示：** 这是最应逐项对照的项目：PhotoStudio 有更硬的像素/区域断言，但应补上 **模型自检、候选比较、原子批处理、审批与用户记忆**。

### 4.10 FormVis / FormLit：同一命令库驱动的 Photoshop + Lightroom 套件

<span class="pill orange">20★ / 11★</span> <span class="pill">FormVis v2.17.2</span> <span class="pill green">Apache-2.0</span>

[nodemode-dev/formvis](https://github.com/nodemode-dev/formvis) 是 Photoshop 式分层编辑器：PSD/PSB、HEIC/RAW/EXR/HDR、蒙版、27 种混合模式、调整层、图层样式、智能对象、本地 Krea 2 Turbo / FLUX.2 klein / LaMa / Real-ESRGAN 与 fal 云生成；UI、CLI、MCP 共用同一命令目录，窗口内还集成 Claude Code、Codex、Ollama 等终端标签。

[nodemode-dev/formlit](https://github.com/nodemode-dev/formlit) 是 Lightroom 式图库/RAW/打印平台：7 个模块、292 个引擎命令、82 个 MCP 工具、978 个预设、26 种语言、LibRaw、本地 AI 蒙版/降噪/选片/描述搜索、扩展系统和 Android 版。

**亮点：** 一个命令库同时驱动 GUI、CLI、MCP 和扩展，Agent 访问还有 Ask/Blocked 权限；FormLit 的图库—显影—打印—发布链路非常完整。

**边界：** 采用量很低，功能面却极宽，版本号与发布节奏都很激进；应把它们当作 **产品形态与架构参考**，而不是“已经稳定可靠”的结论。

**对 PhotoStudio 的启示：** 桌面 Agent 不一定要离开编辑器；把 CLI/Agent 终端嵌入 App，并给 Agent 操作设置显式 Ask/Blocked 权限，能显著降低用户不安。

### 4.11 LucentEdit：品牌风格训练 + PSD/AI 矢量互操作

<span class="pill orange">67★</span> <span class="pill">v0.10.0</span> <span class="pill green">MIT</span>

[Tanvir-Chowdhury/LucentEdit](https://github.com/Tanvir-Chowdhury/LucentEdit) 是轻量 Tauri 版 Photoshop + Illustrator 替代品：位图与矢量同层、50+ 滤镜、PSD 双向分层（组、蒙版、文字、形状、调整层、效果）、AI/EPS/PDF 打开、SVG/PDF 导出、内置 MCP 与实时预览。

**亮点：**

- **Brand Training：** 从品牌历史设计、灵感参考、Avoid 示例学习配色、字体、留白、版式和常见布局，生成 0–100 brand-fit 分数与修正建议；完全离线、无模型训练，profile 是 JSON。
- **设计与摄影合流：** PSD/AI 可编辑图层、文字、矢量、品牌资产库，比 PhotoStudio 更贴近“设计交付”。

**边界：** 活跃度一般、版本较旧；内容感知填充是 PatchMatch 等经典算法，不是生成式；签名/公证/自动更新成熟度需实测。

**对 PhotoStudio 的启示：** 品牌风格 profile 很值得引入到配方系统：不是“套一个滤镜”，而是学习并约束 **字体、配色、留白、Logo 位置、版式规则**，同时给出可解释评分。

### 4.12 Compositor：macOS 原生 Photoshop 工作流的性能与体验标杆

<span class="pill orange">19,484★</span> <span class="pill">v2.2.1</span> <span class="pill green">MIT</span> <span class="pill">macOS only</span>

[robbietilton/Compositor](https://github.com/robbietilton/Compositor) 是 Swift 写的 macOS 原生合成编辑器：图层、蒙版、调整层、滤镜层、图层效果、画笔、Camera Raw、PSD/PSB、RAW/HEIC/TIFF/WebP/SVG/PDF/GIF，支持 MCP 控制与 `.comp` 文件夹格式（PNG 图层 + manifest）。

**亮点：** 原生性能与 macOS 交互；PSD/PSB 真实图层；项目目录可直接由 Agent 写文件并实时更新；MCP 与 UI 同用一套编辑模型。

**边界：** macOS 26+、Apple Silicon、仅英文、单人维护；Windows/Linux 只有非官方移植；功能仍以合成/精修为主。

**对 PhotoStudio 的启示：** 如果继续 Electron，至少要把 **大图内存、渲染节流、导出可靠性、原生菜单与文件系统体验** 做成可测指标；同时 `.pstudio` 可考虑“可读 manifest + 资源目录”的开放格式，便于 Agent 审阅与版本控制。

### 4.13 PhotoPane：轻量安装包、PSD 图层与本地 AI 的平衡

<span class="pill orange">79★</span> <span class="pill">v0.9.2</span> <span class="pill red">AGPL-3.0</span>

[sokoloff-rv/photopane](https://github.com/sokoloff-rv/photopane) 是 Tauri 2 + TypeScript/Canvas/WebGL2 的轻量离线编辑器，Windows 安装包约 9MB、macOS 约 18MB；支持 PSD 分层、蒙版、样式、可编辑文字、GPU 调整链、MI-GAN/LaMa 内容感知、2×/4× 本地超分、批量与内置 Learn PhotoPane 教程。

**亮点：** 在极小体量里同时提供 PSD 图层、本地 AI 修复/放大、批量和教程；产品定位“够用但不臃肿”非常清楚。

**边界：** AGPL；无 MCP/OCR/中文；版本 0.x；本地修复能力取决于模型与硬件。

**对 PhotoStudio 的启示：** 安装包体量、启动时间与“教程贴着工具走”是实际用户价值，不只功能清单。

### 4.14 Koma：Agent 权限、草稿与原始字节保护的最佳 UX

<span class="pill orange">8★</span> <span class="pill">v1.6.0</span> <span class="pill green">MIT</span> <span class="pill">macOS</span>

[nichochar/koma](https://github.com/nichochar/koma) 是 agent-first Mac 照片编辑器：12 个 MCP 工具覆盖联系表、裁切、调色、选片、比较、备注、撤销、保存、恢复；提供 Review Skill；默认 **Drafts Only**，可切换 Edit and Save，也可 **Pause Access** 断开本地客户端；对原地保存格式保留原始字节到隐藏目录，反复调整不会叠加 JPEG 压缩。

**亮点：**

- **权限模型：** 用户明确选择 Agent 能读/写/保存的范围，而不是“连上 MCP 就拥有全部权限”。
- **人机共享状态：** 用户与 Agent 共用滑杆、草稿、撤销和比较视图；Agent 的修改先以草稿呈现。
- **隐私细节：** 预览默认去掉 EXIF/GPS；评审 skill 教 Agent 如何看构图、检查结果和写备注。

**边界：** 小项目，ad-hoc 签名未公证，macOS 限定，只处理单张静态图，无图层/OCR/批量配方。

**对 PhotoStudio 的启示：** 这是 PhotoStudio 做“企业/政务/法务可信 Agent”的直接模板：**默认草稿、显式授权、暂停访问、原图字节保护、预览去元数据、操作说明**。

### 4.15 RawLab：跨端 RAW + 胶片 + 本地 VLM 助手

<span class="pill orange">197★</span> <span class="pill">v0.19.0</span> <span class="pill red">GPL-3.0</span>

[dancancer/RawLab](https://github.com/dancancer/RawLab) 是 C++17/GPU 原生 RAW 暗房，覆盖 macOS/Windows/iOS/Android/Linux；支持 Bayer/X-Trans/X3F/ProRAW/HDR、DCP、胶片外观、局部蒙版、Spot Heal、AI 降噪、Sony Wi-Fi 联机、内置 VLM 暗房助手与 MCP/IPC。

**亮点：** 跨端 RAW 核心、色彩科学与胶片光学很强；本地 Ollama/LM Studio 默认 + BYOK 云；Agent IPC 有同意弹窗、零写入预览、Stop/Undo 和 `user_revoked` 状态。

**边界：** GPL-3.0；新项目、功能面广，稳定性需实测；无中文办公图/OCR。

**对 PhotoStudio 的启示：** Agent 接管 UI 时，应明确区分 **预览、写入、接管、撤销与用户撤回**，并把每次状态变化回传；这是可信自动化的基础。

## 5. 其余项目速览

### 5.1 成熟编辑器、RAW 与图库

| 项目 | 数据快照 | 亮点 | 对 PhotoStudio 的意义 |
|---|---|---|---|
| [GIMP](https://github.com/GNOME/gimp) | 6,695★ · GPL-3.0 · GitHub 为只读镜像 | 成熟图层/蒙版、GEGL、插件、PSD 兼容 | 传统开源 Photoshop 基线；核心无 Agent/MCP |
| [Krita](https://github.com/KDE/krita) | 11,086★ · GPL-3.0 | 绘画/插画、图层、矢量、笔刷、插件 | 创意绘制强；生成式主要靠 Krita AI Diffusion 插件 |
| [RawTherapee](https://github.com/RawTherapee/RawTherapee) | 4,365★ · GPL-3.0 | 深度 RAW 引擎、局部调整、批量/CLI | RAW 算法与 CLI 参照，不适合直接并入 MIT 代码 |
| [miniPaint](https://github.com/viliusle/miniPaint) | 3,541★ · MIT · v5.0.1 | 浏览器本地、图层/蒙版/PSD、本地 WebGPU AI | 轻量 Web 编辑器参照；无 MCP/中文 OCR |
| [PhotoDemon](https://github.com/tannerhelland/PhotoDemon) | 2,470★ · BSD | 便携、轻量、Windows 照片编辑 | 轻量桌面 UX 与兼容性参考 |
| [Patchy](https://github.com/SethRobinson/Patchy) | 1,384★ · MIT | PSD 兼容与 Photoshop 熟悉工作流 | 小体量 PSD 兼容参照 |
| [G'MIC](https://github.com/GreycLab/gmic) | 260★ · CeCILL 2.1 | 滤镜 DSL、CLI、GIMP/Krita 插件 | 滤镜/配方生态和 DSL 设计参考 |
| [Immich](https://github.com/immich-app/immich) | 124,590★ · AGPL-3.0 | 自托管照片/视频备份、移动端、人脸、CLIP 搜索、重复检测 | 消费级图库生态最强；不是修图引擎 |
| [PhotoPrism](https://github.com/photoprism/photoprism) | 40,585★ · AGPL-3.0 | 本地 AI 图库、人脸/标签/语义搜索、地图/相册 | 本地 DAM 参照；与 PhotoStudio 可互补 |
| [LibrePhotos](https://github.com/LibrePhotos/librephotos) | 8,259★ · MIT | 自托管 DAM、人脸/语义搜索、连拍堆叠、pick/reject/color label | 选片与照片管理交互参考 |
| [Ente](https://github.com/ente/ente) | 31,415★ · AGPL-3.0 | 端到端加密云相册、多端备份、本地 Gallery | 隐私与跨端体验参照 |

### 5.2 本地生成式 AI 与基础组件

| 项目 | 数据快照 | 亮点 | 建议关系 |
|---|---|---|---|
| [ComfyUI](https://github.com/Comfy-Org/ComfyUI) | 153,559★ · GPL-3.0 | 节点图工作流、图像/视频/3D、自定义节点、API/MCP | 最值得作为 PhotoStudio 的可选本地生成后端，而非正面竞争 |
| [InvokeAI](https://github.com/invoke-ai/InvokeAI) | 29,518★ · Apache-2.0 | 分层 Canvas、PSD 导出、节点工作流、多模型管理 | 生成式分层/模型管理参考 |
| [Krita AI Diffusion](https://github.com/Acly/krita-ai-diffusion) | 11,135★ · GPL-3.0 | Krita 内 inpaint/outpaint/refine、ControlNet、参考图 | 专业绘画工作流参考 |
| [IOPaint](https://github.com/Sanster/IOPaint) | 23,276★ · Apache-2.0 · **已归档** | 对象擦除/替换、inpaint/outpaint、AnyText、批处理/API | 能力仍可参考，但维护风险明确，不宜直接依赖 |
| [Upscayl](https://github.com/upscayl/upscayl) | 55,126★ · AGPL-3.0 | 跨平台本地 AI 放大 | 可作为“超分”专用后端/模型参考 |
| [LaMa](https://github.com/advimman/lama) | 10,476★ · Apache-2.0 | 大掩码 inpainting 研究/实现 | 本地消除/修复模型参考 |
| [background-removal-js](https://github.com/imgly/background-removal-js) | 7,413★ · AGPL-3.0 | 浏览器/Node 端本地背景移除 | 浏览器侧抠图组件参考；注意 AGPL |

### 5.3 Agent、MCP、批处理与选片

| 项目 | 数据快照 | 亮点 | 对 PhotoStudio 的启示 |
|---|---|---|---|
| [Photoshop MCP](https://github.com/alisaitteke/photoshop-mcp) | 1,256★ · MIT · v1.7.40 | 132 个工具（115 原子 + 17 配方）、批处理、长任务、每步 Undo | 说明高价值 MCP 不在数量，而在原子工具 + 一步配方 + 任务管理 |
| [rawroom](https://github.com/lostsh/rawroom) | 1★ · MIT · v0.2.1 | 纯 Go、RAW/JPEG、LUT/预设、批处理、JSON CLI、MCP、Agent Skill；`analyze` 约 500 tokens、`contact` 把 20 张结果拼成联系表 | 为 token 预算设计工具输出；PhotoStudio 应减少大图/大日志回传，提供联系表与摘要 |
| [lightroom-agent](https://github.com/fadedDexofan/lightroom-agent) | 15★ · MIT | Lightroom 插件 + MCP；以 Lightroom 真实渲染作为 ground truth，写入后回读并返回 `done/partial/failed/unknown` | 可验证编辑应使用“宿主真实渲染 + 回读”作为最终判据 |
| [ToneRelay Lightroom MCP](https://github.com/ReefRuan/tonerelay-lightroom-mcp) | 45★ · AGPL-3.0 | 中文优先；参考图仿色、主体蒙版、批量选片、1–9 版本并排；按需发现工具 | 中文工作流与渐进式工具发现；AGPL 仅作设计参考 |
| [PhotoAgent](https://github.com/mdyao/PhotoAgent) | 125★ · MIT · ICML 2026 Oral | `perceive → MCTS → execute → evaluate → accept/revert`；MCP/CLI/批处理；轨迹/成本 sidecar；个人审美记忆 | 把“生成候选—评估—接受/回退”做成正式闭环；可直接对标 PhotoStudio 的断言/回滚 |
| [Rawer](https://github.com/pkc918/Rawer) | 129★ · Apache-2.0 · v1.0.4 | RAW/蒙版/修复/XMP；Agent 修改时解释“为什么这样调、影响什么” | 把 PhotoStudio 的静态教程升级为“学—评—修”闭环 |
| [DaVinci](https://github.com/ChrisZou/davinci) | 153★ · Apache-2.0 · v1.1.0 | 中文 AI Native 封面编辑器；每层/每操作可 CLI/HTTP；选中图层直接让 Codex/Claude 评论改图；多画板 | 中文办公/封面场景高度重叠；值得借鉴图层级评论与一稿多版 |
| [Koma](https://github.com/nichochar/koma) | 8★ · MIT · v1.6.0 | 12 个 MCP、Drafts Only、Pause Access、原始字节归档、Review Skill | 权限与草稿优先是可信 Agent 的关键 UX |
| [facet](https://github.com/ncoevoet/facet) | 473★ · MIT · v1.35.0 | 本地 9 维评分、逐脸闭眼、连拍/相似组、包围/HDR 序列保护、个人偏好学习、MCP、10 万张虚拟滚动 | PhotoStudio 选片 2.0 的直接标杆 |
| [PixCull](https://github.com/ChrisChen667788/pixcull) | 139★ · MIT · v3.170.0 | 六轴评分 + 理由、按流派阈值、风格 clone、主动学习、XMP/IPTC、盲评/分歧报告 | 专业选片工作流标杆；应补 XMP/IPTC 与可解释理由 |
| [Pelli-Instant](https://github.com/Synapsr/Pelli-Instant) | 39★ · MIT | 100% 本地、Lightroom 键盘习惯、运动模糊/闭眼/曝光 stops、连拍去重、XMP 写回 | 轻量消费级选片 UX 参考 |
| [SuperPicky](https://github.com/jamesphotography/SuperPicky) | 198★ · AGPL-3.0 | 鸟类照片智能选片、批量鸟种识别、Mac/Windows | 垂直题材选片可做深，说明“通用六维”之外还有题材专用权重 |

### 5.4 中文与垂直场景

| 项目 | 数据快照 | 亮点 | 与 PhotoStudio 的关系 |
|---|---|---|---|
| [LiYing](https://github.com/aoguai/LiYing) | 4,271★ · AGPL-3.0 | 中文证件照自动后期流程 | 垂直自动化样本；PhotoStudio 可做“配方包”而非全套重做 |
| [ToneRelay](https://github.com/ReefRuan/tonerelay-lightroom-mcp) | 45★ · AGPL-3.0 | 中文 Lightroom 对话修图、仿色、主体蒙版、批量选片 | 中文 Agent 修图入口的竞争者；AGPL |
| [DaVinci](https://github.com/ChrisZou/davinci) | 153★ · Apache-2.0 | 中文封面/社媒图、图层级 AI、多画板 | 与 PhotoStudio 中文内容生产定位高度接近 |

## 6. 能力矩阵：PhotoStudio 到底强在哪、弱在哪

> 图例：**●** 核心能力；**◐** 部分/插件/可选；**—** 未在官方 README 中作为核心能力出现。该矩阵用于产品定位，不代表实测质量排名。

| 项目 | 本地/离线 | 图层/非破坏 | RAW/DAM | 生成式 AI | Agent/MCP | 中文/OCR | 可验证/回滚 |
|---|---:|---:|---:|---:|---:|---:|---:|
| **PhotoStudio 1.3.1** | ● | ● | — | ◐ | ● | ● | ● |
| PhotoCraft | ● | ● | — | — | ● | — | ◐ |
| LightCraft | ● | ● | ● | ◐ | ● | — | ◐ |
| RAWmakase | ● | ◐ | ● | ● | ● | — | ◐ |
| RapidRAW | ● | ◐ | ● | ● | — | — | ◐ |
| darktable 5.8 | ● | ◐ | ● | ◐ | ● | — | ◐ |
| AfterFrame | ● | ◐ | ● | ◐ | ● | ● | — |
| Kokon | ● | ◐ | — | ● | ● | — | ◐ |
| Scumble | ◐ | ● | — | ● | ● | — | ◐ |
| pedit | ◐ | ● | — | ● | ● | — | ● |
| FormVis | ● | ● | ◐ | ● | ● | — | ◐ |
| FormLit | ● | ● | ● | ◐ | ● | ◐ | ◐ |
| LucentEdit | ● | ● | — | ◐ | ● | — | ◐ |
| Compositor | ● | ● | ◐ | ◐ | ● | — | ◐ |
| PhotoPane | ● | ● | — | ● | — | ◐ | ◐ |
| GIMP / Krita | ● | ● | ◐ | ◐ | ◐ | ◐ | — |

### 矩阵解读

- **PhotoStudio 的优势是“组合”，不是单项第一。** 中文 OCR、可验证编辑、GUI+MCP+批处理+教程组合起来仍很稀缺；但每一项都有强邻，不能把任意单项当作护城河。
- **PhotoStudio 的短板是“深度与可测性能”。** 没有 RAW/色彩科学；PSD 保真度远弱于 PhotoCraft/Compositor/LucentEdit；没有生成式；Windows 未实机验证；图库/选片规模与专业度远弱于 AfterFrame/facet/PixCull。
- **最危险的替代路径：** 用户用 AfterFrame/facet 管理选片，用 RAWmakase/RapidRAW 显影，用 Kokon/Scumble 生成，用 PhotoCraft/LucentEdit 精修，再用 rawroom/pedit 的 MCP 交给 Agent。PhotoStudio 若只提供“通用工具”，很容易被拆分替代。
- **最稳的整合路径：** 把 PhotoStudio 做成“中文内容生产 Agent 工作台”：导入/选片 → 配方 → 修改 → 断言/证据 → 批量交付；底层通过 CLI/插件桥接 RAW/生成模型，而不是全部自研。

## 7. 对 PhotoStudio 的十条建议

### 7.1 P0：把“可验证编辑”产品化成证据包

PhotoStudio 已有 `snapshot / inspect / assert / diff / rollback`，这是最值得放大的资产。建议把一次 Agent 修改打包为可导出、可审阅、可归档的 **Change Evidence Bundle**：

- 输入文件 SHA-256、尺寸/色彩空间、原始副本或只读引用；
- 修改前后预览图、区域 diff 热图、OCR 前后文本、主色/直方图/bbox/alpha 等指标；
- 操作轨迹：工具名、参数、配方版本、模型/provider、每一步耗时；
- 断言清单：`size / pixel / region_color / no_red_boxes / text_contains / history_contains` 等结果；
- 失败与回滚记录、人工审批人、时间戳、最终输出 SHA-256；
- 导出 `report.json + report.html/pdf + before/after.png`，并允许在 UI 里“一键查看证据包”。

**理由：** 竞争对手在“生成”上更强，但在“我为什么能相信这次 AI 修改”上，PhotoStudio 已有工程基础。把内部断言变成用户看得懂、能交付给老板/客户/审计者的报告，差异会立刻可感知。

### 7.2 P0：引入 Koma 式权限模型与隐私预览

建议把 MCP/内置助手权限拆成显式模式：

- **草稿模式（默认）**：Agent 只能生成新图层/快照，不能覆盖原文件；
- **需批准模式**：保存、覆盖、导出、批量替换需用户确认；
- **受控编辑模式**：用户按文件夹/文档授权；
- **暂停访问**：一键断开 MCP 客户端；
- **隐私预览**：默认在截图/预览中去掉 EXIF/GPS；保存前可剥离元数据和嵌入缩略图；
- **原始字节保护**：对 JPEG/PNG 等原地格式保存原始副本，避免反复有损编辑叠加压缩。

### 7.3 P0：统一命令目录、参数自描述与“按需工具发现”

PhotoCraft、LightCraft、FormVis 的共同点不是“MCP 工具多”，而是 **每个 UI 动作都是可发现、可调用、可撤销的命令**。PhotoStudio 应做一次完整审计：

- UI 能做的操作，MCP 是否都能做；MCP 能做的操作，UI 是否能看到/撤销；
- 每个工具提供 `description / inputSchema / 示例 / 前置条件 / 是否破坏性 / 是否可撤销`；
- 提供 `get_guide`、按任务搜索工具、上下文裁剪与联系表，避免一次性塞给模型 55 个工具；
- 给 Agent 提供“预览—测量—检查—回滚”的标准循环，而不只是执行函数。

### 7.4 P0：批处理升级为可观测任务系统

把 `--batch` 从“循环执行配方”升级为：

- 每个文件的状态机：排队/运行/成功/失败/跳过/已回滚；
- 进度、取消、暂停、重试、断点续跑；
- 失败原因与截图/日志；一键重试失败项；
- 批量前后对照、联系表、HTML/JSON 报告；
- 服务化接口（loopback HTTP/stdio worker），与 UI 任务中心共享；
- 输出目录冲突策略、只读源目录、原子写入与哈希校验。

### 7.5 P1：选片 2.0，不要再只做“六维打分”

优先级建议：

1. **逐脸闭眼/眯眼、表情与脸部质量**（facet/PixCull 已有）；
2. **运动模糊 vs 方向性纹理**、曝光偏差 stops、噪点/锐度分区；
3. **连拍相似组、曝光包围、全景/HDR 序列保护**；
4. **个人风格学习**：从用户保留/删除/星级中学习权重，显示置信度；
5. **题材预设**：人像、活动、风光、鸟/生态、商品图；
6. **XMP/IPTC 写回**与 Lightroom/Capture One 双向工作流；
7. **盲评与分歧报告**：让用户校准模型，而不是只看一个总分。

### 7.6 P1：让 AI 结果图层化、候选化

参考 Scumble/Kokon：

- 局部重绘、消除、扩图、背景替换、超分结果默认成为新图层/蒙版；
- 保留 2–8 个候选，允许并排比较、局部混合；
- 自动颜色/光线匹配与边缘融合，匹配强度可调；
- 结果携带模型、prompt、seed、耗时、许可证来源；
- 不覆盖原图，所有生成步骤可撤销。

### 7.7 P1：Agent 与用户的“双向选择桥 + 任务中心”

参考 AfterFrame：

- 用户在画布选图层/区域/照片，Agent 直接获得 `selection` 上下文；
- Agent 的筛选/修改结果在 UI 中高亮、滚动定位、显示来源；
- Agent 的长任务进入统一活动栏，可见进度、日志、暂停、取消；
- 支持“评论某图层 → 修改 → 回复说明”的对话式编辑；
- 所有 Agent 操作与用户操作共享 Undo/Redo 和快照。

### 7.8 P1：配方 2.0 + 技能包 + 品牌风格

参考 RAWmakase/rawroom/LucentEdit：

- `.psrecipe` 增加 `schema_version`、变量、条件分支、前置检查、预期输出和断言；
- 配方可导出为“技能包”：示例图 + 配方 + 模板 + 教程 + 检查清单 + 许可证；
- 支持“品牌 profile”：字体、色板、Logo 安全区、版式规则、禁用项与 brand-fit 评分；
- 配方执行生成独立报告，失败不污染后续步骤；
- 允许从教程一键生成配方草稿，再让用户审阅。

### 7.9 P1：把教程升级为“学—评—修”

PhotoStudio 已有 9 节离线教程，这是少见的资产。下一步参考 Rawer/PhotoPane：

- 每节课绑定示例图、练习任务、可执行的配方骨架；
- 用户做完后自动检查：曝光/裁切/文字/合规/构图提示；
- 给出“为什么”的解释与下一步建议；
- 记录学习进度，但不强制上传数据；
- 极简模式中把“我想学”与“帮我修”连接起来。

### 7.10 P2：用桥接补 RAW、PSD、生成模型，不重造底层

- **RAW：** 通过 LibRaw / RawTherapee CLI / RAWmakase CLI 桥接，提供“在 PhotoStudio 中调用 RAW 显影并回写图层/配方”的体验；短期不做完整色彩科学。
- **PSD：** 至少保住组、文字、蒙版、调整层、混合模式与效果；可与 PhotoCraft 的 crate/测试语料做设计对照，但注意许可证与实现边界。
- **生成：** 支持 ComfyUI / Ollama / LM Studio / 任意 OpenAI 兼容端点，能力探测 + 模型许可提示；不自建节点图引擎。
- **DAM：** 可提供“轻量目录/最近文件/批量队列”，不要一开始挑战 Immich/AfterFrame 的全量图库。

## 8. 90 天路线图与不做清单

### 8.1 建议路线图

| 周期 | 优先级 | 交付 | 验收标准 |
|---|---|---|---|
| 第 1–30 天 | P0 | 证据包 v1、权限模式、任务中心/取消、工具自描述、Windows 实机验证 | 任意 Agent 修改可导出 HTML/JSON 证据；默认不覆盖原图；批量可取消/重试；关键 UI 操作均可经 MCP 复现 |
| 第 31–60 天 | P1 | 选片 2.0、AI 结果图层/候选、双向选择桥、配方技能包、品牌 profile | 闭眼/运动模糊/序列保护可用；生成结果为独立图层；选中对象可交给 Agent；配方可分享并可断言 |
| 第 61–90 天 | P2 | RAW 桥接、PSD 保真度提升、XMP/IPTC、英文文档与社区模板 | RAW 可无损回写；PSD 组/文字/蒙版往返明显改善；选片结果可回写 Lightroom；社区能安装并复用模板 |

### 8.2 不建议做

1. **不建议正面拼 Photoshop 全量 parity。** PhotoCraft、Compositor、LucentEdit、GIMP、Krita 已有多年或超高速积累，PhotoStudio 应做垂直闭环。
2. **不建议自研 RAW 解码和完整色彩科学。** 接入 LibRaw/RawTherapee/RAWmakase 更划算。
3. **不建议自建节点式生成引擎。** 直接适配 ComfyUI/InvokeAI/Ollama/本地模型；PhotoStudio 做图层化、验证和交付。
4. **不建议比 MCP 工具数量。** Photoshop MCP 132、Scumble 137、pedit 83；55 个已经足够，下一步应比工具语义、上下文、验证和权限。
5. **不建议把“本地”说成绝对。** 如果依赖 Magpie、ComfyUI、BYOK 云模型或远程 worker，应在 UI 明确标注当前模型、数据路径、是否上传、许可证与离线降级状态。
6. **不建议复制 AGPL/GPL/非商业代码。** 只学架构、接口和交互；引入依赖前做许可证审计。

## 9. 最终定位建议

> **建议对外一句话：**  
> **PhotoStudio 是中文优先、本地优先、可验证的 Agent 图像工作台：从选片、改字、脱敏、配方批量到修改证据包，一次完成。**

这个定位同时避开三类不利战场：

- 不与 PhotoCraft/LightCraft/darktable 拼 RAW/PSD/Photoshop 全量功能；
- 不与 Kokon/ComfyUI 拼基础模型与节点能力；
- 不与 Immich/AfterFrame/facet 拼海量图库与 DAM。

PhotoStudio 的主战场应是：**中文内容生产、办公图与电商图、隐私脱敏、可验证 Agent 交付、可复用配方和批量流水线**。先把“证据包 + 权限 + 任务系统 + 选片 2.0”做成能被用户直接感知的闭环，比再增加二十个工具更重要。

## 10. 数据与主要来源

> 以下链接均为 2026-12-28 快照核对入口；版本、star、README 能力会继续变化。

### 直接竞争项目

- [PhotoCraft](https://github.com/storytold/photocraft) · [v0.24.6](https://github.com/storytold/photocraft/releases/tag/v0.24.6)
- [LightCraft](https://github.com/storytold/lightcraft) · [v0.24.0](https://github.com/storytold/lightcraft/releases/tag/v0.24.0)
- [RAWmakase](https://github.com/pch/rawmakase) · [v0.15.0](https://github.com/pch/rawmakase/releases/tag/v0.15.0)
- [RapidRAW](https://github.com/CyberTimon/RapidRAW) · [v1.7.5](https://github.com/CyberTimon/RapidRAW/releases/tag/v1.7.5)
- [Compositor](https://github.com/robbietilton/Compositor) · [v2.2.1](https://github.com/robbietilton/Compositor/releases/tag/v2.2.1)
- [darktable 5.8.0](https://github.com/darktable-org/darktable/releases/tag/release-5.8.0)
- [AfterFrame](https://github.com/YIWANG3/AfterFrame) · [v0.5.31](https://github.com/YIWANG3/AfterFrame/releases/tag/v0.5.31)
- [Kokon](https://github.com/GabrieleLozupone/kokon) · [v0.14.0](https://github.com/GabrieleLozupone/kokon/releases/tag/v0.14.0)
- [Scumble](https://github.com/scumble-app/scumble) · [v0.1.65](https://github.com/scumble-app/scumble/releases/tag/v0.1.65)
- [pedit / editorimage-ai](https://github.com/metiutek/editorimage-ai)
- [FormVis](https://github.com/nodemode-dev/formvis) · [FormLit](https://github.com/nodemode-dev/formlit)
- [LucentEdit](https://github.com/Tanvir-Chowdhury/LucentEdit) · [v0.10.0](https://github.com/Tanvir-Chowdhury/LucentEdit/releases/tag/v0.10.0)
- [PhotoPane](https://github.com/sokoloff-rv/photopane) · [v0.9.2](https://github.com/sokoloff-rv/photopane/releases/tag/v0.9.2)
- [Koma](https://github.com/nichochar/koma) · [v1.6.0](https://github.com/nichochar/koma/releases/tag/v1.6.0)
- [RawLab](https://github.com/dancancer/RawLab) · [v0.19.0](https://github.com/dancancer/RawLab/releases/tag/v0.19.0)

### Agent / MCP / 选片

- [Photoshop MCP](https://github.com/alisaitteke/photoshop-mcp)
- [rawroom](https://github.com/lostsh/rawroom)
- [lightroom-agent](https://github.com/fadedDexofan/lightroom-agent)
- [ToneRelay Lightroom MCP](https://github.com/ReefRuan/tonerelay-lightroom-mcp)
- [PhotoAgent](https://github.com/mdyao/PhotoAgent)
- [Rawer](https://github.com/pkc918/Rawer)
- [DaVinci](https://github.com/ChrisZou/davinci)
- [facet](https://github.com/ncoevoet/facet)
- [PixCull](https://github.com/ChrisChen667788/pixcull)
- [Pelli-Instant](https://github.com/Synapsr/Pelli-Instant)
- [SuperPicky](https://github.com/jamesphotography/SuperPicky)

### 成熟生态与组件

- [GIMP](https://github.com/GNOME/gimp) · [Krita](https://github.com/KDE/krita) · [RawTherapee](https://github.com/RawTherapee/RawTherapee)
- [Immich](https://github.com/immich-app/immich) · [PhotoPrism](https://github.com/photoprism/photoprism) · [LibrePhotos](https://github.com/LibrePhotos/librephotos) · [Ente](https://github.com/ente/ente)
- [ComfyUI](https://github.com/Comfy-Org/ComfyUI) · [InvokeAI](https://github.com/invoke-ai/InvokeAI) · [Krita AI Diffusion](https://github.com/Acly/krita-ai-diffusion) · [IOPaint](https://github.com/Sanster/IOPaint) · [Upscayl](https://github.com/upscayl/upscayl)
- [miniPaint](https://github.com/viliusle/miniPaint) · [PhotoDemon](https://github.com/tannerhelland/PhotoDemon) · [Patchy](https://github.com/SethRobinson/Patchy) · [G'MIC](https://github.com/GreycLab/gmic)

### PhotoStudio 基线

- [PhotoStudio README](https://github.com/sungwsx/photostudio/blob/main/README.md)
- [PhotoStudio Releases](https://github.com/sungwsx/photostudio/releases)
- 本机快照：`v1.3.1`，`MIT`，`5★ / 0 fork`，最近提交 `5156492`。
