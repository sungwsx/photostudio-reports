# PhotoStudio 竞品分析与差异化功能建议

> 2026-12-27 · v1.3 · 基于 PhotoStudio v1.3.1 现状（本地 main，已发布 v1.3.1）与公开资料整理 · 供产品决策参考
>
> **v1.3 复核修订（芒果/claude 二轮复核）**：矩阵「生成式填充/扩图/重绘」Topaz/Luminar 改 ◐（Topaz 无、Luminar 有 GenErase/GenSwap/GenExpand）；本地阵营表述改为「多数英文优先；仅 Chromatelier 有图层/蒙版/RAW，均无 PSD 往返、无中文 OCR 改字、无『可验证编辑』」；ImSpec→ImgSpec（浏览器本地，Photoroom 为云）；路线图 3–6 个月顺延为 7–11。
>
> **v1.2 勘误与补全（芒果/claude 复核）**：① Luminar Neo 并非「无生成式填充」—— Skylum 官方对比页列有 GenErase / GenSwap / GenExpand（本地默认 + 部分云，仍无 Agent/MCP）；② 补全 Evoto 计费细节（1 credit/导出、低质量导出免费、Starter 800 $80/年≈$0.10/张、Basic Plus 3600 credits $242/年、7 天试用 50 credits、AI Lab 生成按次扣点）、FilterPixel DeepCull 云端按 shoot 计费、Aftershoot Select 100% 本地无张数上限 $10/月、Narrative Select 不限项目/图片数；③ 明确生成式边界：Nano Banana 3 的「图层分解」是 3–6 层**栅格 PNG**（非调整层/文字层），生成式派均无 PSD/文字样式/可验证编辑/回滚且云端按量；④ Photoshop AI Assistant 的 AI Markup（画+prompt）与「标注驱动编辑」撞题 → 我们的差异在本地离线 + 可验证 + 多色框/编号/箭头 + 替换真实素材。
>
> **v1.1 增补**：补入海外/国内竞品素材（由芒果/claude 检索提供）—— Photoshop AI Assistant 与 2026-08 新功能、Adobe for Claude MCP 最新规模、Evoto、Aftershoot / FilterPixel / Narrative Select（AI 选片）、像素蛋糕 PixCake 10.0、醒图专业版、Nano Banana 3 / GPT Image 2.6、本地/隐私 AI 编辑器新兴阵营（Kokon / Imference / Chromatelier / KiwiPix / Fotometis 等）、AI 摄影点评与电商合规工具；并据此新增「对话→配方→批量」「学-评-修」「电商主图合规」「标注驱动编辑」「多模型并排对比」「隐私清理套件」「国产 Agent 手脚」等候选。

## 0. 结论先行

**PhotoStudio 不应做「又一个 Photoshop / 美图秀秀」，而应坐实「本地优先、可验证、Agent 原生的中文修图引擎」这个生态位。**

- **巨头已经把「AI 一句话改图」做成标配**：Photoshop 有 Firefly 生成式填充 / Harmonize / 物体移除，Canva 有 Magic Studio，美图/醒图把消除、改字、抠图、证件照做成了消费级工具；Adobe 在 2026 年上线了 **Adobe for Creativity MCP**（50+ 工具，覆盖 Photoshop / Lightroom / Firefly / Express / Premiere 等），Canva、Figma 也都有官方 MCP —— **「有 AI」「有 MCP」本身不再差异化**。
- **真正还空着的差异点有六个**：
  1. **可验证的 AI 修图**（每步有快照 / diff / 断言 / 回滚，能出「修改报告 / 证据包」）—— 大厂都没有把「验过才算好」做成产品能力；
  2. **完全本地 + 可插拔本地模型**（离线生成式编辑：inpaint / 扩图 / 消除，接入 FLUX.1 Kontext、Qwen-Image-Edit、Ollama、ComfyUI 等本地端点）—— Topaz 本地但只做增强；Luminar 本地默认 + GenErase/GenSwap/GenExpand（部分云、订阅、无 Agent/可验证）；PS / Canva / Firefly 生成式在云端；
  3. **中文办公图 / 截图工作流**（改字、改数字、脱敏、证件照、扫描件、电商尺寸包，一键配方）—— 美图/醒图有零散工具但云端账号制、无 Agent 接口、无可验证编辑；
  4. **配方 / 技能可分享**（`.psrecipe` + `.pstudio` 模板 + 教程练习 + MCP 工具包 → 「技能包」生态）；
  5. **批量流水线**（监听文件夹 / 拖入即处理 / 批量前后对照 / 批量回滚 / CLI + CI）—— 现有 Batch.ai、Batch Develop 都是云端或 Lightroom 插件；
  6. **学-评-修 / 标注驱动 / 电商合规**（选片评分 → 指出问题 → 对应教程 → 一键修 → 前后对比；红框换图扩展为多色框/编号/箭头；电商主图白底/占比/最小边/水印合规检查）—— 点评类 App 不能修、Adobe Learn 是英文、合规工具多为云或浏览器插件。
- **建议优先级**：先做「可验证修图报告」「本地模型直连（离线生成式编辑）」「中文办公图一键配方」「配方市场」「批量流水线」；「AI 选片升级」「多方案对比」「隐私体检」「教程→试一试闭环」紧随其后；**不要**正面做通用文生图、海量模板、美颜算法、RAW 全解码 / 云相册。
- **2026 竞品新动向（v1.1 增补）**：Photoshop 已上线 **AI Assistant**（自然语言多步编辑、语音指令、AI Markup；2026-03-10 web/移动公测、06-19 desktop early beta）与 2026-08-27 的 Light Adjustment Layer、Instruct Edit with Masks（Firefly Image 5）、Generative Upscale、Harmonize；Lightroom 16.1 / 10.1 可一键关闭生成式 AI；**Adobe for Claude** 官方 MCP 已到 50+ 工具（目录列 67 项）。国内**像素蛋糕 PixCake 10.0** 用「AI 点修 + 像素助手 Agent + 按张计费」跑通人像批量；**Aftershoot / FilterPixel / Narrative Select** 占住 AI 选片；**Evoto** 按张计费做人像批量；**Nano Banana 3 / GPT Image 2.6** 把生成式编辑拉到 4K/8K + 图层分解。同时出现一批本地/隐私 AI 编辑器（Kokon、Imference、Chromatelier、KiwiPix 内置 MCP、Fotometis），多数英文优先；仅 Chromatelier 有图层/蒙版/RAW，均无 PSD 往返、无中文 OCR 改字、无「可验证编辑」。
- **结构性差异（价格）**：竞品几乎全是订阅或按张计费（Adobe $19.99–22.99/月、Evoto $80/年 800 credits、像素蛋糕 ¥299/800 张≈¥0.31–0.37/张、Aftershoot $10/月）；PhotoStudio 免费开源（MIT）+ 本地 + 可验证 + 中文 + 可接豆包/Claude/Codex 是结构性优势。

---

## 1. 竞品格局（2026 年末）

### 1.1 传统桌面专业

| 产品 | 定位 | AI / 关键能力 | 本地/离线 | MCP / Agent | 价格模式 | 相对 PhotoStudio 的强弱 |
| --- | --- | --- | --- | --- | --- | --- |
| **Adobe Photoshop** | 专业图像编辑标准 | Firefly 4 生成式填充、Harmonize、物体移除、生成式扩图；**AI Assistant**（自然语言多步编辑、语音指令、AI Markup，2026-03 web/移动公测、06-19 desktop early beta）；2026-08-27 Light Adjustment Layer、Instruct Edit with Masks（Firefly Image 5）、Generative Upscale；**Adobe for Claude MCP**（50+ 工具/目录 67 项，2026-04-28 上线，云端改副本） | 桌面本体可离线，但生成式 AI 走云 | 官方 MCP（托管，Express/Firefly 深度，不是桌面 PS 深度；只服务 Claude 等云侧） | 订阅：Photography plan $19.99/月、PS 单应用 $22.99/月、CC Pro $69.99/月 | 强：功能深度、生态、品牌；弱：贵、重、云端依赖、MCP 能力浅 |
| **Affinity Photo** | 买断制专业修图 | 传统图层/RAW/调色强，几乎无生成式 AI | 是 | 无 | 买断 | 强：买断、RAW；弱：无 AI、无 Agent |
| **Pixelmator Pro** | Mac 原生专业 | 本地 AI（超分、Clean Up 等，Apple 芯片） | 是 | 无 | 买断 | 强：Mac 体验；弱：仅 Mac、无 MCP/批处理生态 |
| **GIMP / Krita** | 开源替代 | 传统编辑；Krita 偏绘画；无官方 AI Agent | 是 | 社区插件 | 免费 | 强：免费/开源；弱：体验与 AI 弱 |
| **Topaz Photo（原 Photo AI）** | 本地增强 | 本地降噪、锐化、放大、修复；强调隐私 | **本地优先** | 无 | 订阅/买断 | 强：本地模型质量；弱：只做增强，不做图层/文字/Agent |
| **Luminar Neo** | 摄影增强/创意 | 本地默认、部分云；GenErase / GenSwap / GenExpand（Skylum 官方对比页）、天空替换、人像增强 | 部分 | 无 | 订阅/买断 | 强：人像/天空/生成式修补；弱：无 Agent、无 MCP、无图层体系 |
| **Capture One / Lightroom** | RAW 与照片管理 | 调色、目录管理、AI 蒙版；Lightroom Classic 16.1 / LR 10.1（2026-12）可一键关闭生成式 AI、AI Denoise 扩到非 RAW、AI Edit Status | 桌面 + 云 | Lightroom 有云 API；社区有 lightroom-agent（MCP server + LrC 插件，选片/调色/导出，在 Lightroom 渲染结果上验证） | 订阅 | 强：RAW/管理；弱：非「编辑引擎」 |

### 1.2 AI 原生消费级 / 轻量工具

| 产品 | 定位 | 关键能力 | 本地/离线 | MCP | 价格 | 备注 |
| --- | --- | --- | --- | --- | --- | --- |
| **Canva（Magic Studio）** | 大众设计 + 快改 | Magic Edit / Grab / Eraser、背景生成、放大、模板 | 云 | **Canva MCP** | 免费 + 订阅 | 模板与协作强；专业编辑弱 |
| **Adobe Express** | 轻量设计 | Firefly 快改、模板 | 云 | Adobe MCP 覆盖 | 免费 + 订阅 | 与 Canva 同层 |
| **Pixlr** | 网页轻修图 | AI 生成填充、消除、滤镜 | 云 | 无 | 免费 + 订阅 | 网页入口 |
| **Photoroom** | 电商商品图 | 去背景、商品图、批量 | 云 | 无 | 订阅 | 电商场景垂直 |
| **美图秀秀** | 国内消费级工具集 | 消除、改字、抠图、证件照、扫描件、海报拼图、电商套图、AI 动漫 | 云 + 本地混合 | 无 | 免费 + 会员 | 工具链全、门槛低；账号/云依赖 |
| **醒图** | 国内人像/调色 | 人像精修、胶片滤镜、RAW、批量调色；**醒图专业版桌面端**（2026-03 Mac / 04 Win，字节）：RAW、500+ RAW 批量、图层蒙版、色彩分级、12K 导入、队列导出 | 部分本地 | 无 | 免费 + 会员 | 人像/调色/RAW 批量强 |
| **Evoto** | 人像批量精修 | 100+ AI 工具（磨皮/祛痘/去皱/美体/祛眼镜反光、AI Color Match、背景替换、批量、联机拍摄）；无图层（DCW 2026-02-13 评测：credit 制是最大障碍、仍需 PS 配合） | 云 + 客户端（Mac/Win） | 无 | 按导出 1 credit/张（低质量导出免费、编辑免费）；Starter 800 $80/年≈$0.10/张；Basic Plus 3600 credits $242/年；7 天试用 50 credits；AI Lab 生成按次扣点 | 人像批量强；按张计费、无图层、无 Agent |
| **像素蛋糕 PixCake 10.0** | 国内人像批量 | 中性灰磨皮、AI 液化、AI 追色 2.0 风格迁移、换天空、证件照换衣、闭眼修复、宠物修图；真 RAW 16bit/ProPhoto/2000+ 机型；**AI 点修**（点一点/一句话）；**像素助手 Agent**（2026-03 内测，自然语言调度、任务清单、挑片初筛，已接入 OpenClaw） | 客户端 + 云 | 无（Agent 为自有） | 按张计费：¥299/年 800 张、¥3680/年 12000 张、¥9980/年 36000 张（≈¥0.31–0.37/张） | 人像批量/RAW/多端强；按张计费、闭源、非 Agent 开放 |
| **Google Photos Magic Editor / Apple Photos Clean Up** | 系统相册级 | 一句话重绘、消除、扩展 | 部分本地 | 无 | 免费（系统） | 入口无敌；专业能力浅 |

### 1.3 生成式模型派

| 产品/模型 | 形态 | 关键能力 | 本地可跑 | 备注 |
| --- | --- | --- | --- | --- |
| **FLUX.1 Kontext [dev] / FLUX.2** | 开源权重 | 指令式图像编辑、迭代改图稳定 | 可（ComfyUI 等，16GB 显存级） | 编辑一致性口碑好 |
| **Qwen-Image-Edit（20B / 2511）** | 开源权重（阿里） | 本地指令编辑、文字精度强 | 可（本地推理） | 「本地编辑模型」代表 |
| **Nano Banana 3**（2026-12-08） | 云 | 1K/2K/4K/8K、1:4–1:8/8:1 宽高比、最多 14 参考图、Google 搜索 grounding、thinking level minimal/medium/high、图层分解 3–6 层 PNG、对象分割、硬 mask 编辑；仅付费层 | 否 | 能力最强一档；但输出是**栅格 PNG**（图层也是栅格，非调整层/文字层），无 PSD/文字样式/可验证编辑/回滚 |
| **即梦 / 可灵 / 豆包** | 国内云 | 文生图、图生图、局部重绘、视频 | 否 | 国内流量入口 |
| **Krea / Magnific / Freepik** | 云 | 实时生成、放大、风格 | 否 | 创意向 |
| **GPT Image 2.6** | 云 | 最高 3840×2160，$30/百万输出 token（与 NB3 同价）；仅 Images API（无 /v1/responses） | 否 | 通用入口；栅格输出 |

### 1.4 Agent 原生 / 开发者向

| 产品 | 形态 | 关键能力 | 备注 |
| --- | --- | --- | --- |
| **Adobe for Creativity MCP** | 官方托管 MCP | 50+ 工具，编排 Photoshop / Lightroom / Firefly / Express / Premiere / Stock | 云端改副本；深度不及桌面 PS |
| **Canva MCP / Figma MCP** | 官方 MCP | 设计上下文与生成 | 设计/营销向，非像素级验证 |
| **Blender MCP / Autodesk MCP** | 官方/社区 | 3D 流程 | 非 2D 修图 |
| **社区 Photoshop MCP（loonghao 等）** | 社区 MCP | 通过 photoshop-python-api 控制 PS | 依赖装 PS、Windows/macOS 差异 |
| **rawroom** | 开源（Go，2026-11） | 离线 RAW/JPEG 显影、LUT、预设、批量；**JSON CLI + MCP**，专为 AI agent | 无 GUI、无图层/文字/OCR；「agent 原生修图」的直接同生态参照 |
| **Batch.ai / Batch Develop** | 云 / Lightroom 插件 | AI 批量修图（描述一次，批量处理） | 批量场景参照，云端/插件形态 |

### 1.5 新兴本地 / 隐私 / Agent 原生阵营（2026）

| 产品 | 形态 | 关键能力 | 相对 PhotoStudio |
| --- | --- | --- | --- |
| **darktable 5.6**（2026-06） | 开源 RAW 显影 | 首批 AI：单击主体→矢量蒙版、本地 ML 降噪/放大；AI 默认 opt-in | 强：RAW/显影；弱：无 Agent/图层文字/OCR |
| **digiKam** | 开源照片管理 | 本地人脸模型 | 强：管理；弱：编辑浅 |
| **Kokon** | 本地 AI 编辑器 | 本地 GPU、Qwen-Image 2.1、无上传无账号 | 同路线（英文、无图层/PSD/验证） |
| **Imference Desktop** | 本地 AI 编辑器 | 92 个本地模型 | 模型多；无图层/Agent |
| **Chromatelier** | 本地 AI 编辑器 | 8 个本地 AI 模型 + 图层/蒙版/RAW/矢量/视频 | 功能广；无 MCP/验证 |
| **Pluto Photos** | 本地买断 | $29 买断离线 | 价格向 |
| **KiwiPix**（2026-12） | Rust+Tauri 19MB | 20 工具 + 本地 AI + **内置 MCP server** | 最接近的「本地+MCP」参照；无图层/PSD/中文/验证 |
| **Pixtorium** | 对话式本地 | on-device AI，可交给 AI agent | 对话向 |
| **Fotometis** | 本地/BYO 模型 | 本地微调 LLM 或 BYO model，助手与用户同一套工具，非破坏编辑 | 「助手=用户工具」思路接近 |

**赛道专玩家**：

| 赛道 | 代表 | 关键事实 | PhotoStudio 的机会 |
| --- | --- | --- | --- |
| AI 选片 | Aftershoot、FilterPixel、Narrative Select | Aftershoot 30+ 因子、闭眼/重复检测，**Aftershoot Select 100% 本地、无 shoot cap/credit、$10/月（年付）**；FilterPixel AI 打分排序，**DeepCull 打分 pass/priority 云端、按 shoot 计费**（实测 2740 张→1073 选/81 拒/1586 待定）；Narrative Select 对焦/眼部检测+分组、不限项目/图片数 | 「闭眼/糊片/重复检测」已被 Aftershoot 做熟 → 差异只能在**本地 + 免费无张数限制 + 选完直接进编辑/配方 + 可验证**（选片→修图→交付闭环） |
| AI 摄影点评/学习 | REVIEWR、ShotLearn、ShutterCoach、Evalens、Photo Coach | 6 维评分、revisions/quests、多模型评分；均移动/网页+云端，**不能修图** | 「学-评-修」闭环 + 离线教程 |
| 电商合规/批量 | Photoroom（Batch 250 张、Amazon 合规）、ImgSpec（浏览器本地：白底/92% 填充/2000px）、TapCub、Pixelcut Bulk、Claid API | 云或浏览器；规则固定 | 本地合规检查 + 一键修复 + 多尺寸 + 批量 |

### 1.6 竞争维度矩阵（PhotoStudio vs 代表竞品）

图例：● 强 / ◐ 部分 / ○ 无

| 维度 | PhotoStudio 1.3.1 | Photoshop | Canva | Topaz/Luminar | 美图/醒图 | rawroom | Adobe MCP |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 本地 / 离线可用 | ●（渲染层 0 外网；AI 经本机网关，可选本地模型） | ◐（AI 需云） | ○ | ●（部分） | ◐ | ● | ○（云） |
| 图层 / 非破坏编辑 | ●（图层、组、蒙版、调整图层、滤镜图层） | ● | ○ | ○ | ○ | ○ | ◐（改副本） |
| Agent 工具调用（MCP） | ●（55 工具，stdio + 本机 HTTP） | ◐（官方 MCP 深度浅） | ●（设计向） | ○ | ○ | ●（CLI + MCP） | ● |
| **可验证编辑**（快照/diff/断言/回滚） | **●（唯一）** | ○ | ○ | ○ | ○ | ○ | ○ |
| 中文 OCR 改字 / 隐私打码 | ●（离线 chi_sim+eng，原位改字、脱敏） | ◐（云） | ○ | ○ | ◐（改字/消除，云） | ○ | ○ |
| 批量 / 配方 / CLI | ●（`.psrecipe` + `--batch`） | ◐（动作/脚本） | ○ | ◐ | ◐ | ● | ○ |
| 内置教程 / 学习 | ●（9 节 + 搜索 + 练习） | ◐（Adobe 学习中心，站外） | ◐（站外） | ◐ | ◐ | ○ | ○ |
| 极简 AI 界面（非专业用户） | ●（极简 / 全功能双模式） | ○ | ● | ○ | ● | ○ | ○ |
| 自带模型 / 可换模型 / 思考深度 | ●（本机 Magpie，多模型 + reasoning effort） | ○（固定 Firefly） | ○ | ○ | ○ | ○ | ○ |
| 生成式填充 / 扩图 / 重绘 | ◐（经模型工具，无本地生成模型） | ● | ● | ◐（Topaz 无；Luminar 有 GenErase/GenSwap/GenExpand） | ◐ | ○ | ● |
| 人像美颜 / 精修 | ○ | ◐ | ◐ | ◐ | ● | ○ | ◐ |
| RAW / 照片管理 | ○ | ◐ | ○ | ◐ | ◐（醒图 RAW） | ●（RAW） | ◐（Lightroom） |
| 模板 / 设计 / 协作 | ○ | ○ | ● | ○ | ◐ | ○ | ◐ |
| 移动端 | ○ | ● | ● | ◐ | ● | ○ | ○ |
| 价格 | 免费开源 | 订阅 | 免费+订阅 | 订阅/买断 | 免费+会员 | 开源 | 订阅/免费额度 |

**读矩阵**：PhotoStudio 在「本地 + 可验证 + MCP + 中文 OCR + 教程 + 极简双模式」这一列组合上几乎没有对手；短板是生成式能力、RAW、美颜、模板、移动端 —— 这些恰恰是巨头最卷、最不值得正面竞争的地方。

**v1.1 补充**：1.5 的新兴本地/隐私阵营说明「本地」本身也在被追赶（KiwiPix 已内置 MCP、Kokon/Chromatelier 有本地模型），但多数英文优先，仅 Chromatelier 有图层/蒙版/RAW；均无 PSD 往返、无中文 OCR 改字、无「可验证编辑」，也无教程/选片；Aftershoot/Evoto/像素蛋糕证明「选片/人像批量」是付费意愿最强的单点，但都是闭源、按张/订阅、无可验证编辑，且选片与修图割裂。

---

## 2. 空白与差异化机会（按建议优先级）

评分：差异化潜力 / 用户价值 / 实现成本（低-中-高）→ 建议。

### P0 — 立刻做，强化护城河

#### ① 可验证 AI 修图报告（Edit Receipt / 修改证据包）
- **做什么**：每次 AI 或批量修改后自动生成一份「修改报告」：修改前/后对照图、改动区域 bbox、像素 diff 热区、用到的工具与参数、快照 ID、一键回滚；可导出 PNG/PDF/JSON，也能作为 MCP 结果返回给 Agent。
- **为什么差异化**：Photoshop / Canva / 美图都只给「结果」，不给「证据」；连 Adobe for Claude 官方 MCP 与社区 lightroom-agent 也都是「只改不验」（后者仅在 Lightroom 渲染结果上做验证）。企业、政务、媒体、电商最怕「AI 改坏了说不清」。PhotoStudio 已有 `photo_snapshot` / `photo_diff` / `photo_assert` / `photo_restore_snapshot` / 40 步历史，做成用户可见的「报告 / 编辑审计日志 / 变更单」成本低、感知强。
- **成本**：低-中。**壁垒**：高（数据模型 + 工作流先发）。

#### ② 本地模型直连（BYOM 2.0）+ 离线生成式编辑
- **做什么**：在现有本机 Magpie 网关之外，支持任意 OpenAI 兼容本地端点（Ollama / llama.cpp / LM Studio / vLLM）与本地图像编辑模型（FLUX.1 Kontext、Qwen-Image-Edit、SDXL inpaint、Real-ESRGAN 等，经 ComfyUI 或本地 runner），把「局部重绘 / 扩图 / 消除 / 超分 / 修复」做成 `photo_*` 工具与界面操作，全程离线。
- **为什么差异化**：Topaz 本地但只做增强；Luminar 本地默认 + GenErase/GenSwap/GenExpand（部分云/订阅，无 Agent/可验证）；PS/Canva/Firefly 生成式在云端且按量收费。2026 年虽冒出 Kokon（本地 Qwen-Image 2.1）、Imference（92 本地模型）、Chromatelier、KiwiPix（内置 MCP）、Fotometis 等本地阵营，但**多数英文优先；仅 Chromatelier 有图层/蒙版/RAW，均无 PSD 往返、无中文 OCR/改字、无「可验证编辑」**。PhotoStudio 可做「离线 + 可插拔模型 + 可验证编辑 + Agent 可调 + 中文」，面向隐私敏感（医疗、政务、法务、未发布产品图）与无外网环境。
- **成本**：中-高。**壁垒**：高（工程集成 + 工作流 + 隐私叙事）。

#### ③ 中文办公图 / 截图工作流工具箱（一键配方）
- **做什么**：把已有能力（离线 OCR 改字、隐私打码、去背景、主体选择、裁剪、滤镜、批量）打包成场景配方：
  - 「截图改字 / 海报改数字」（OCR 定位 → 原位重绘 → 校验，v1.3 前实测过「6000万→7700万」这类改字）；
  - 「发布前脱敏」（人脸 / 证件 / 车牌 / 二维码 / 电话地址本地打码 + 导出报告）；
  - 「证件照 / 扫描件增强」「电商主图尺寸包」「公众号头图 / 封面尺寸包」「批量水印 / 批量改名」。
- **为什么差异化**：美图/醒图有零散工具但账号制、云端、无 Agent 接口、无「可验证」；PhotoStudio 可做到离线、一键、可批量、可回滚。**可加「电商主图合规检查器」**：本地检查白底 RGB 255、主体占比、最小边、水印/文字 OCR → 一键修复 + 多尺寸导出（Photoroom 为云；ImgSpec 为浏览器本地处理、规则固定）。
- **成本**：低-中（多为现有能力的配方化 + 少量 UI）。**壁垒**：中-高（中文场景 + 配方生态）。

#### ④ 配方 / 技能市场（Recipe Hub）
- **做什么**：`.psrecipe` 配方 + `.pstudio` 模板 + 教程练习 + MCP 工具包 → 可导入/导出的「技能包」；App 内浏览、一键应用、本地目录 + GitHub 社区仓库；极简模式里直接「帮我改证件照 / 电商主图 / 脱敏发布」。
- **为什么差异化**：大厂模板库是「设计模板」，不是「可执行的修图工作流」；Agent 时代的技能包（类似 Claude Skills / GPTs）还没有修图领域的玩家。**新增「对话 → 配方 → 批量」**：把一次成功的 AI 对话 / 工具调用序列直接保存成 `.psrecipe`，再批量跑（现有 AI 助手 + 配方/批处理可打通）。
- **成本**：中。**壁垒**：中-高（网络效应）。

#### ⑤ 批量流水线（监听文件夹 / 拖入即处理 / CI）
- **做什么**：在 `--batch` 和 `.psrecipe` 基础上加：监听文件夹（Dropbox/下载目录/扫描仪目录）、拖入即处理、批量前后对照、批量失败回滚、CLI + GitHub Actions 集成、处理报告（见 ①）。
- **为什么差异化**：Batch.ai / Batch Develop 是云或 Lightroom 插件；本地 + 配方 + 可验证 + Agent 可调用是空位；电商（含主图合规）、自媒体、政务扫描件都是高频批量场景。
- **成本**：低-中。**壁垒**：中。

### P1 — 3-6 个月，扩展场景与留存

#### ⑥ AI 选片助手升级（从「选最佳」到「选片交付」）
- 现有：2–30 张本地六项评分 + 中文理由 + 连拍去重 + 可选模型精排。
- 市场：Aftershoot（30+ 因子、闭眼/重复检测，Aftershoot Select 100% 本地、无张数上限、$10/月年付）、FilterPixel（AI 打分排序，DeepCull 打分/priority 云端、按 shoot 计费）、Narrative Select（眼部/对焦检测+分组，不限项目/图片数）已证明付费意愿 —— 也说明「闭眼/糊片/重复检测」不是空白，**差异只能落在本地 + 免费无张数限制 + 选完直接进编辑/配方 + 可验证**。
- 升级：闭眼 / 表情 / 糊片 / 过曝检测、相似组自动选优、保留/淘汰标记、交付清单导出（CSV/HTML）、摄影师批量选片工作流；**选片结果直接进修图/批量配方**（选片→修图→交付闭环）。**本地离线、中文、不上传照片、可验证**是差异。

#### ⑦ 多方案对比 / 版本分支 + 多模型并排
- 同一张图让 AI 出 2–3 个方案（不同风格/裁剪/修图），并排对比、选优合并；编辑历史分支、快照对比。
- **多模型并排对比**：利用本机 Magpie 的多模型 + 思考深度，同一提示让 2–3 个模型各出一版（带各自 diff），并排选最好；这是「自带模型/可换模型」的直接变现点，Adobe/Canva/美图都没有。

#### ⑧ 隐私体检（发布前合规报告）
- 本地检测人脸、证件、车牌、二维码/条码、电话地址、水印，生成「隐私风险清单 + 一键脱敏 + 脱敏报告」；完全离线。
- 加 **EXIF/GPS/缩略图剥离**（KiwiPix 提示：EXIF 内嵌缩略图常被忽略，脱敏要连缩略图一起清）+ 批量人脸/文字打码。面向自媒体、政务、医疗、教育、企业宣发。

#### ⑨ 教程 → 试一试 → 自检闭环（学-评-修）
- 教程每节内置示例图 + 「在 PhotoStudio 中试一试」一键载入并执行对应操作（调整/滤镜/构图裁剪/导出），用 `assert`/`diff` 自动检查结果；「学-练-评」闭环。
- **学-评-修闭环**：`best-photo` 六维评分 → 指出问题（糊/暗/构图）→ 跳对应教程 → 一键修 → 前后对比。点评类 App（REVIEWR / ShotLearn / ShutterCoach / Evalens）只能评不能修，Adobe Learn 是英文站外内容。

#### ⑩ 团队 / 局域网 Agent 接入与审计 + 标注驱动编辑 + 国产 Agent 手脚
- 现有 MCP loopback HTTP 扩展到可选局域网 / 配对码 + 审计日志（谁在何时改了什么、可回滚）、团队模板/配方共享；面向小团队与企业内网（配合本地模型直连 ②）。
- **标注驱动编辑**：红框换图（已有）扩展为多色框 / 编号 / 箭头 / 文字批注 → 按标注定位替换或重绘，适合展板/PPT/海报更新（ti615j 展板改数字已实证）。注意：Photoshop AI Assistant 的 **AI Markup（画 + prompt）已撞题** —— 我们的差异在**本地离线、可验证（diff/回滚）、多色框/编号/箭头、按标注替换为真实素材**（而非云端重绘）。
- **豆包 / 国产 Agent 的「图像手脚」**：中文 MCP 向导 + loopback HTTP + 本地执行；Adobe 官方 MCP 只服务 Claude 等云侧且改云端副本，国产 Agent（豆包等）缺少本地、可验证的图像编辑手脚。

### P2 — 跟随，不作为差异化主打

- RAW 解码 / 照片管理（Lightroom / Capture One / 醒图专业版强）
- 人像美颜 / 精修（美图 / 醒图强）
- 模板设计 / 协作（Canva / 稿定强）
- 通用文生图 / 海量风格模型（即梦 / FLUX / Midjourney 强）
- 移动端（先做桌面；移动端作为「查看/轻改/同步配方」入口即可）
- 云相册 / 订阅 SaaS

---

## 3. 建议路线图

### 0–3 个月（低成本、高感知、直接可传播）
1. **可验证修改报告 / 证据包**（①）—— 把现有 snapshot/diff/assert/rollback 产品化，MCP 返回 report 路径/ID。
2. **中文办公图一键配方**（③）—— 改字、脱敏、证件照、电商/公众号尺寸包，5–8 个内置配方 + 极简模式入口。
3. **教程→试一试闭环**（⑨）—— 每节配示例图与一键操作。
4. **批量监听文件夹 + 处理报告**（⑤）—— 在 `--batch` 上演进。
5. **配方/模板导入导出 + 官方配方包**（④ 的 MVP）；**对话 → 配方 → 批量**（一次成功的 AI 对话存成 `.psrecipe`）。
6. **电商主图合规检查器**（③ 子项）与**标注驱动编辑**（⑩ 子项，红框→多色框/编号/箭头）。

### 3–6 个月（护城河）
7. **本地模型直连 + 离线生成式编辑**（②）—— Ollama/ComfyUI 适配、inpaint/outpaint/消除/超分工具化。
8. **AI 选片助手升级**（⑥）、**多方案对比 + 多模型并排**（⑦）与**学-评-修闭环**（⑨）。
9. **隐私体检报告 + EXIF/缩略图清理**（⑧）。
10. **技能包社区（Recipe Hub 线上仓库）** 与 **团队/局域网 MCP 审计**（⑩）。
11. **补齐 parity**：RAW 解码（对标 darktable / 醒图专业版 / 像素蛋糕）、Windows 实机验证。

### 衡量指标建议
- 激活：极简模式「打开照片 → 说需求 → 导出」完成率；配方一键使用次数。
- 信任：修改报告生成率 / 回滚率；AI 修改被接受率。
- 生态：配方/技能包导入导出数、MCP 调用量（外部客户端）、GitHub Star / 社区配方数。
- 批量：监听文件夹/批处理任务数、批量处理张数。

---

## 4. 定位与目标人群

**一句话定位**：**「本地优先、可验证、Agent 可调用的中文 AI 修图引擎」**——不会 PS 的人一句话改图，会 Agent 的人（Claude / Cursor / Codex / 豆包）通过 MCP 真改图并拿到可验证的修改报告。

| 人群 | 痛点 | PhotoStudio 的钩子 |
| --- | --- | --- |
| 不想学 PS 的个人 / 自媒体 | 功能太复杂、模板同质化 | 极简模式 + 教程 + 一键配方 + 本地规则离线可用 |
| 电商 / 中小企业 | 批量主图、改字改价、隐私、成本 | 批量流水线 + 改字/尺寸配方 + 修改报告 |
| 政务 / 医疗 / 法务 / 研发 | 图片不能出本机、要留痕 | 全离线 + 本地模型 + 脱敏体检 + 可验证报告 |
| 摄影师 | 选片累、批量调色、交付 | AI 选片 + 批量配方 + 非破坏编辑 |
| AI Agent 用户 / 开发者 | Agent 只能「生成图」，不能「精修真实图」 | 55 工具 MCP + 可验证编辑 + 本机/局域网接入 |

---

## 5. 风险与边界

- **大厂把 Agent 编辑变成标配**：Adobe（50+ 工具 MCP）、Canva、Figma 都在 2026 年开放 Agent；差异化只能靠**本地/离线、隐私、可验证、中文场景、可插拔本地模型**，不要拼「工具数量」。
- **生成式能力差距**：不自研基础模型；走「接入本地开源模型（FLUX Kontext / Qwen-Image-Edit 等）+ 可验证编辑工作流」，用工程与信任取胜。
- **Windows 实机验证**：交叉构建未在 Windows 实机跑；批量/本地模型功能上线前需补 Windows 验证。
- **性能与包体**：本地模型体积大，应做成「可选下载/外部端点」，不塞进安装包。

---

## 6. 参考来源

- Adobe for creativity MCP（50+ 工具、云端副本、Express/Firefly 深度）：<https://www.reviewramble.com/mcp-tools/adobe-for-creativity> · <https://www.redsharknews.com/anthropic-claude-creative-connectors-adobe-blender-autodesk> · <https://www.toools.design/blog-posts/best-mcp-servers-for-designers>
- Adobe / Canva / Figma / Maxon 向 AI Agent 开放（2026-12）：<https://mobaeo.com/en/blog/adobe-canva-figma-and-maxon-open-their-creative-apps-to-ai-agents-that>
- Canva MCP：<https://www.canva.com/canva-mcp/> · Figma MCP：<https://www.figma.com/mcp/>
- AI 图像编辑器对比（Photoshop / Canva / Luminar Neo / Photoroom / Topaz）：<https://www.datacamp.com/blog/best-ai-photo-editor> · <https://toolsdepth.com/comparisons/photo-editors-2026-comparison/> · <https://www.techsuggest.io/blog/best-ai-photo-editing-tools-in-2026/>
- 隐私与本地处理（Topaz / Luminar）：<https://neobp.com/ai-tools/ai-image-editing-tools-comparison-2026/> · <https://www.pryv.ai/ai-tools/topaz-ai>
- 美图秀秀 vs 醒图（国内修图工具链、人像/RAW/批量）：<https://mydown.yesky.com/news/390376.html> · <https://mydown.yesky.com/news/372243.html>
- 本地开源编辑模型（FLUX.1 Kontext / Qwen-Image-Edit）：<https://forgepc.co.uk/versus/flux-1-kontext-vs-qwen-image-edit> · <https://vramready.com/guides/image-editing-16gb-kontext-vs-qwen-image-edit/> · <https://global1.news/alibabas-qwen-image-edit-dethrones-flux-kontext-ydu>
- rawroom（开源、离线、JSON CLI + MCP 的 agent 原生修图）：<https://github.com/lostsh/rawroom>
- Batch.ai（Lightroom 批量 AI）：<https://batch.ai/> · Batch Develop：<https://batchdevelop.com/>
- Photoshop Agentic AI 早期演示：<https://petapixel.com/2025/04/22/adobe-coder-shares-glimpse-of-agentic-ai-future-of-photoshop/>
- 社区 Photoshop MCP：<https://github.com/loonghao/photoshop-python-api-mcp-server>

### v1.1 增补来源（芒果/claude 检索，Exa 网页搜索）

- Photoshop AI Assistant：<https://blog.adobe.com/en/publish/2026/03/10/image-editing-just-got-smarter-with-ai-photoshop-firefly> · <https://techcrunch.com/2026/03/10/adobe-is-debuting-an-ai-assistant-for-photoshop/> · <https://community.adobe.com/announcements-698/photoshop-desktop-ai-assistant-early-beta-1628556>
- Photoshop 2026-08-27 更新（Light Adjustment Layer / Instruct Edit with Masks / Generative Upscale / Harmonize）：<https://blog.adobe.com/en/publish/2026/08/27/new-photoshop-innovations-bring-you-more-choice-control-at-every-stage-of-your-creative-process>
- Lightroom Classic 16.1 / LR 10.1 新功能：<https://helpx.adobe.com/lightroom-classic/desktop/introduction-to-lightroom-classic/whats-new.html> · <https://helpx.adobe.com/lightroom/desktop/introduction/whats-new.html>
- Adobe 定价：<https://www.technobezz.com/is-adobe-creative-cloud-worth-it>
- Adobe for Claude（官方 MCP，50+ 工具 / 67 项）：<https://blog.adobe.com/en/publish/2026/04/28/adobe-for-creativity-connector> · <https://claude.com/marketplace/plugins/adobe-for-creativity> · <https://storyflow.so/blog/best-mcp-servers-for-photographers-2026>
- 社区 Lightroom / Adobe MCP：<https://github.com/fadedDexofan/lightroom-agent> · <https://github.com/theogandolphe/lightroom-mcp-bridge> · <https://presetsagent.com/>
- Evoto：<https://www.evoto.ai/ai-photo-editor> · <https://support.evoto.ai/understanding-evoto-credits-and-pricing/> · <https://www.digitalcameraworld.com/tech/software/evoto-ai-review>
- Topaz / Luminar：<https://macmyths.com/luminar-neo-vs-topaz-photo-ai-which-one-should-you-buy-in-2026/> · <https://www.itechguides.com/luminar-neo-vs-topaz-photo-ai-which-one-should-you-buy/>
- AI 选片（Aftershoot / FilterPixel / Narrative Select）：<https://imagic.ink/blog/ai-photo-culling-software-comparison-2026> · <https://tovstudiophoto.com/ai-culling-tools-aftershoot-narrative-filterpixel-2026/> · <https://aftershoot.com/blog/best-filterpixel-alternatives/>
- Canva Magic Studio：<https://www.canva.com/features/ai-photo-editing/>
- Nano Banana 3 / GPT Image 2.6：<https://www.datastudios.org/post/nano-banana-3-vs-gpt-image-2-6-comparison> · <https://ppl.studio/blog/nano-banana-3-review>
- 像素蛋糕 PixCake 10.0：<https://www.pixcakeai.com/> · <https://www.cpanet.cn/detail_news_142785.html> · <https://wiki.pixcakeai.com/guide/16823.html> · <https://www.leikeji.com/article/79518>
- 美图/醒图（含醒图专业版桌面）：<https://mydown.yesky.com/news/390376.html> · <https://www.aigc.cn/sites/110908.html>
- 本地/隐私 AI 编辑器：<https://www.darktable.org/2026/06/meet-darktable-5.6-ai-tools/> · <https://kokon.app/> · <https://chromatelier.ampunkt.technology/en/> · <https://dev.to/daniel_hou/kiwipix-i-built-a-19mb-offline-image-studio-in-rust-tauri-with-20-tools-local-ai-and-a-gk0> · <https://fotometis.app/>
- AI 摄影点评/学习：<https://reviewr.studio/learn> · <https://shuttercoach.app/> · <https://evalens.app/>
- 电商合规/批量：<https://www.photoroom.com/blog/image-compliance-tool-for-ecommerce> · <https://imgspec.com/>
- v1.2 补充来源：Luminar Neo 生成式能力（Skylum 官方对比）：<https://skylum.com/topaz-vs-luminar> · Evoto 计费：<https://www.evoto.ai/payment/> · FilterPixel 对比：<https://filterpixel.com/filterpixel-vs-narrative-select> · Narrative Select 对比：<https://weddingworkflowlab.com/culling/narrative-select-vs-filterpixel/> · AI 选片实测：<https://adventureweddingacademy.com/culling-software-for-photographers/> · Nano Banana 3 评测：<https://lobehub.com/blog/nano-banana-3-vs-gpt-image> · <https://www.datacamp.com/blog/nano-banana-3-vs-gpt-image-2-6> · <https://fuser.studio/articles/nano-banana-vs-gpt-image>
