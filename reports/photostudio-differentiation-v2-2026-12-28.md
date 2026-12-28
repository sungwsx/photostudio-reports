# PhotoStudio 差异化功能点调研 v2

> 2026-12-28 · 基于 PhotoStudio v1.3.1 现状（本地 main，已发布 v1.3.1）与 12-27 竞品分析 v1.3 续作 · 回答「还有哪些可以优化的差异化功能点」

## 0. 结论先行

**一句话：PhotoStudio 的差异化不应该是「更多工具」，而是把已有的三张牌打成产品：① 可验证（snapshot / diff / assert / rollback）；② 真实可编程画布 + MCP（55 工具、39 in-app 工具）；③ 本地/离线 + 中文 OCR 改字/脱敏。** 下面 5 个 P0 建议按「差异化 × 成本 × 可演示」排序：

| 排序 | 差异化功能点 | 为什么是差异化（竞品空白） | 现有基础 | 成本 |
| --- | --- | --- | --- | --- |
| **P0-1** | **智能改字 / 锁版式改稿**（OCR 定位 → 字体/字重/颜色/间距/倾斜匹配 → 原位重绘 → diff 校验 → 批量） | Photoshop/Canva/美图有「改字」，但没有「锁版式 + 可验证 + 批量 + 离线 + 中文」；我们把 6000万→7700万 的真实案例产品化 | `detect_text` / `replace_text` / `redact_sensitive` / `assert text_contains` / `diff` / 批量配方 | 中（2–3 周） |
| **P0-2** | **可验证修改报告 / 证据包（Edit Receipt）**：每次 AI/批量修改自动生成 before/after、改动 bbox、diff 热区、工具调用、快照 ID、一键回滚；导出 PNG/PDF/JSON/HTML | 大厂只给结果不给证据；Adobe for Claude、lightroom-agent 都是「只改不验」 | `snapshot` / `inspect` / `assert` / `diff` / `restore` / 40 步历史 | 低–中（1–2 周） |
| **P0-3** | **中文办公图一键配方 + 电商主图合规检查器**：截图改字、发布前脱敏（含 EXIF/缩略图）、证件照、电商白底/主体占比/最小边/水印 OCR → 一键修复 + 多尺寸 | 美图/醒图是云账号制；Photoroom/ImgSpec 是云或浏览器插件；无「本地 + 可验证 + 批量」 | 现有 6 个模板（电商多尺寸/证件照/隐私打码/截图标题栏/水印/公众号封面）+ 已有能力 | 低（1–2 周） |
| **P0-4** | **配方 2.0 / 技能包（Workflow Pack）**：`.psrecipe` 升级为带变量、验收规则（assert）、权限（是否联网/是否覆盖）、审批节点、失败恢复、运行报告的「工作流包」；同时发一套 **Agent Skills**（教 Claude/Codex/DSH 调用 PhotoStudio MCP 做改字/脱敏/批量/选片） | 大厂模板是设计模板，不是可执行的修图工作流；Agent 时代还没有修图领域的技能包 | 配方 / `--batch` / MCP / `photo_assert` | 中（2–4 周） |
| **P0-5** | **批量流水线 + Windows 实机验证**：监听文件夹/拖入即处理、批量前后对照（contact sheet）、批量回滚、CI/CLI 退出码；Windows GitHub Actions 跑 selftest/e2e + 实机冒烟 | Batch.ai / Batch Develop 是云或 Lightroom 插件；PhotoStudio 的 Windows 版目前只有交叉构建、未实机验证（最大 parity 缺口） | `--batch`、`photo_batch_apply`、recipes | 低–中（2–3 周） |

**1–2 周就能做的 Quick Wins（高感知、低成本）**：① 极简模式加「一键配方」入口（改字 / 脱敏 / 证件照 / 电商尺寸 / 去背景）；② AI 回复附「修改卡片」（before/after + diff + 一键回滚）；③ 教程每节加示例图 + 「试一试」+ 断言；④ 官方配方包扩到 20+ 场景（.psrecipe）；⑤ `.cube` LUT 导入 + 滤镜包；⑥ 英文界面/文档（GitHub 开源受众）；⑦ Windows CI（`windows-latest`）跑 selftest/e2e。

**不建议做**：通用文生图/图生图模型竞赛、海量模板素材库、美颜/液化、RAW 全解码与照片管理、云相册/协作、移动端优先、继续堆「工具数量」。

---

## 1. 现状盘点（v1.3.1）

**已有（代码/文档核实）**
- 画布与编辑：图层（16 混合模式）/选区/画笔/橡皮/油漆桶/吸管/文字/形状/6 种调整/40 步历史/`.pstudio`；非破坏：调整图层、图层蒙版、图层组、滤镜调整图层。
- 可验证：`photo_snapshot`（24 个内存快照）/`photo_list_snapshots`/`photo_restore_snapshot`、`photo_inspect`（bbox/主色/直方图/alpha）、`photo_assert`（size/pixel/region_color/no_red_boxes/layer_exists/layer_count/text_contains/history_contains，`rollback_on_fail`）、`photo_diff`（changed_pixels/fraction/bbox/max_delta/mean_delta）。
- 本地智能：离线 OCR（chi_sim+eng）`photo_detect_text`、`photo_replace_text`（按 OCR 行覆盖 + 重画文字层）、`photo_redact_sensitive`（手机号/身份证/邮箱/长数字/自定义，像素化打码）；`photo_select_subject`、`photo_remove_background`、`photo_replace_background`；PSD 导入导出（RGB 8-bit 普通图层，组展平、文字转栅格）。
- 选片：`photo_pick_best` 2–30 张、6 维评分、dHash 连拍分组、可选 Magpie 精排、离线降级。
- 滤镜：25 款离线 + 强度 + 当前/所有图层/滤镜调整图层；`photo_list_filters`/`photo_apply_filter`。
- 配方/批量：6 模板、`.psrecipe`、`{{var}}`、多尺寸 outputs、`--batch` CLI、`photo_apply_recipe`/`photo_list_templates`/`photo_batch_apply`。
- AI 助手：OpenAI Agents SDK harness + 本机 Magpie 网关；流式/工具调用/审批/整轮撤销/上下文压缩/附件/红框换图/按模型思考深度。
- 界面与内容：极简（AI 自然语言 + 离线本地规则 chips）/全功能双模式；离线摄影教程 5 类 9 节 + 全文搜索 + 权威来源。
- 更新与分发：v1.3.1 修复更新链路（Electron 网络栈 + 后台自动下载 + SHA256 校验 + 重启确认）；无遥测/无账号；渲染层 `connect-src 'none'`；MCP stdio + loopback HTTP；macOS 13+ x64、Windows x64（交叉构建，未实机验证）；中文；MIT。
- 测试：selftest 397/397（1440）· 402/402（1040）；e2e 多套（QA 39、filters 48、best-photo 31、ui-modes 25、workspace/tutorials 21、updater 29、ai 31、ai-upload 16、ai-offline 4、mcp 18/54/8、batch 5）。

**短板（相对竞品与用户场景）**
- 没有「把验证能力产品化」的 UI/交付物（snapshot/diff/assert 只在 MCP 与内部，普通用户看不到）。
- OCR 改字只有「覆盖 + 重画」，**没有字体/字重/颜色/间距/倾斜的自动匹配**（6000万→7700万 是手工做出来的）。
- 配方只有 6 个模板，缺「验收规则/权限/审批/运行报告」，不可作为可信工作流分享。
- 批量缺「监听文件夹/前后对照/批量回滚/CI」。
- 没有本地生成式模型直连（inpaint/扩图/超分）；没有 Windows 实机验证；没有英文 UI；没有 LUT 导入；没有插件/技能生态。

---

## 2. P0 差异化功能（含具体 spec）

### P0-1 智能改字 / 锁版式改稿（中文办公图杀手级）
- **用户故事**：我只有一张成图（展板/海报/电商图/公众号图），要改一个数字/几个字，但我没有源文件。上传 → 选中文字区域（或自动 OCR）→ 输入新文字 → 自动匹配原字体风格 → 重绘 → 输出「改好了，差异仅在 xx 区域，其余像素未动」的报告；同类图可批量。
- **现状基础**：`detect_text`（OCR 行 bbox）、`replace_text`（采样背景覆盖 + 画文字层）、`assert text_contains`、`diff`、批量配方。
- **要补的能力**：
  1. **字体风格估计**：从原文字区域估计字号/字重（笔画粗细）/颜色（核心暗像素中位数）/字间距（字符连通域中心距）/倾斜角（基线拟合）/背景渐变（上下采样线性插值）；在系统字体（PingFang SC Semibold/Medium、Hiragino Sans GB W6、STHeiti 等）中做字形相关匹配，选最接近者；渲染后与原字形做 NCC 对比，不达标提示手动选字体。
  2. **版式保持**：按原字符中心逐个摆放（不要整串渲染，避免字距偏差）；对倾斜行做小角度旋转；背景用局部渐变重建（而非纯色）；与周围文字的遮挡/层级保持不变。
  3. **验收**：自动 `diff` 报告（changed bbox 应落在目标文字区域 ± 容差）；`assert text_contains` 复检（注意 OCR 在大图/拼贴干扰下可能读不出，需允许 `ocr:false` 降级）；失败自动回滚。
  4. **批量**：配方里写 `replace_text` 步骤（`match`/`bbox`/`text`），对同版式多张图批量执行。
  5. **MCP**：`photo_replace_text` 增加 `auto_style: true`（自动匹配字体/颜色/间距/倾斜）、`keep_layout: true`；新增 `photo_analyze_text_style`（返回估计的字号/字重/颜色/间距/倾斜/候选字体）。
  6. **UI**：全功能模式「文字 → 智能改字」；极简模式加「改字」入口（上传 → 框选 → 输入新字 → 确认）。
- **验证**：用 6000万→7700万 展板案例做回归（目标：大字拼贴改 7 + 小字行 7700，diff 只在目标区域）；selftest 增补；e2e 用合成图（不同字体/颜色/倾斜）测试。
- **成本**：2–3 周（核心是字体匹配 + 版式保持 + 验收）；**差异化：高**（PS 无「锁版式」、Canva/美图云端、无 diff 报告）。

### P0-2 可验证修改报告 / 证据包（Edit Receipt）
- **用户故事**：AI 改完图，我要一眼知道「改了哪里、改了多少、有没有动到别的地方」，并且能一键回滚；批量处理后要一份可存档的验收报告。
- **现状基础**：`snapshot` / `inspect` / `assert` / `diff` / `restore` / 40 步历史。
- **要补的能力**：
  1. **Edit Receipt 数据结构**（JSON schema v1）：`{id, at, doc, before_hash, after_hash, changed_pixels, changed_fraction, bbox, max_delta, mean_delta, tool_calls[], snapshots[], assertions[], rollback}`。
  2. **MCP**：`photo_edit_report`（返回/保存当前或指定历史步的 receipt，支持 `before_snapshot`/`after_snapshot`/`history_step`）；`photo_export_report`（PNG 对照图 / PDF / HTML / JSON）；`photo_assert` 增加 `report: true`（把断言结果写进 receipt）。
  3. **UI**：右侧「修改记录」面板（每步：缩略图 + diff 热区 + 改动像素数 + 一键回滚 + 导出报告）；AI 聊天回复里附「修改卡片」（before/after + diff + 回滚按钮）；批量运行结束弹「批量报告」（每张的 receipt + 总览）。
  4. **默认验证模式**：AI 每次修改自动 snapshot，并在回复前跑基础断言（尺寸不变 / 改动范围合理 / 关键区域颜色）；失败自动回滚并提示。
- **验证**：selftest（receipt 字段、diff 数值、回滚恢复像素）；e2e（AI 改图 → 报告卡片出现 → 回滚后像素一致）；批量报告 HTML 自包含。
- **成本**：1–2 周（数据已有，主要是产品化）。**差异化：最高**（竞品无「证据包」）。

### P0-3 中文办公图一键配方 + 电商主图合规检查器
- **一键配方（内置 8–12 个）**：截图改字/改数字；发布前脱敏（文字 + 人脸 + EXIF/GPS/缩略图）；证件照（换底/裁切/排版）；电商主图合规（白底 RGB 255、主体占比、最小边、水印/文字 OCR）；电商多尺寸；公众号封面；批量水印；扫描件增强（去阴影/提亮/锐化/纠偏）。
- **电商合规检查器**：本地检查（白底像素占比/主体 bbox 占比/最小边/是否含水印文字 OCR/文件大小/格式）→ 输出「合规清单 + 一键修复（扩白底/裁切/去水印/导出多尺寸）」；规则可配置（Amazon 白底 85%+、2000px 等）。
- **隐私脱敏升级**：现有 OCR 脱敏 + 人脸/证件/车牌/二维码（本地检测模型可选，macOS 可用 Vision 框架离线、Windows 打包轻量 ONNX 模型）+ EXIF/GPS/缩略图剥离（`photo_strip_metadata`）。
- **验证**：用合成电商图/证件照/截图测试；断言（白底 RGB 255、主体占比阈值、OCR 不再检出敏感词）；批量 e2e。
- **成本**：1–2 周（多数是配方 + UI 向导 + 少量检测）。**差异化：高**（本地 + 可验证 + 批量 + 中文）。

### P0-4 配方 2.0 / 技能包（Workflow Pack）+ Agent Skills
- **配方 2.0**：在 `.psrecipe` 里增加 `assert`（验收规则）、`permissions`（`network: false`、`overwrite: false`）、`approval`（人工确认节点）、`on_fail`（rollback/stop/continue）、`report`（生成 receipt）、`inputs/outputs` 约束；运行返回逐步骤结果 + 报告；本地导入导出 `.psrecipe`；MCP `photo_run_workflow`。
- **Agent Skills 包**（`photostudio-skills`）：给 Claude / Codex / DSH 用的技能文件（SKILL.md + 示例 prompt + MCP 调用约定）：`改字`、`脱敏`、`电商合规`、`批量出图`、`选片`、`可验证修图`；让 Agent 不用猜参数就能正确调用 55 个 MCP 工具（类似 vibehw-stack 把硬件流程做成 23 个 Agent Skills 的思路）。
- **验证**：配方校验器（schema）+ 运行器测试；skill 包示例在 e2e 里用 fake MCP 跑通。
- **成本**：2–4 周（配方 2.0 中；Agent Skills 低）。**差异化：中–高**（Agent 生态位）。

### P0-5 批量流水线 + Windows 实机验证
- **批量流水线**：`--watch <dir>`（监听文件夹，拖入/新文件自动按配方处理，输出到指定目录，失败重试/记录）；`--batch` 生成 before/after contact sheet + 报告；批量回滚（按 receipt 恢复）；CI 退出码（0/1）与 JSON 摘要。
- **Windows**：GitHub Actions 加 `windows-latest` job（`npm run build`、selftest、e2e_batch_cli、e2e_mcp），并在真机（或 VM）跑打包版冒烟；修复 Windows 特有路径/编码问题。
- **验证**：CI 绿；Windows 实机 selftest 397/397；watch 模式 e2e。
- **成本**：2–3 周。**差异化：中**（批量场景）+ **补齐最大 parity 缺口**。

---

## 3. P1 差异化机会

1. **本地模型直连 + 离线生成式编辑**：支持 OpenAI 兼容本地端点（Ollama / llama.cpp / LM Studio）与本地图像编辑模型（FLUX.1 Kontext / Qwen-Image-Edit，经 ComfyUI 或本地 runner），工具化 `photo_inpaint` / `photo_outpaint` / `photo_upscale` / `photo_remove_object`；全程离线 + diff/rollback；与 Topaz/Luminar（本地但功能固定）、PS/Canva（云端）区分。成本高（4–8 周），但护城河最深。
2. **AI 选片升级**：在现有 6 维评分 + 连拍分组上加 闭眼/表情/糊片/过曝检测、相似组自动选优、保留/淘汰标记、交付清单（CSV/HTML）、选片 → 一键进批量配方。差异：本地 + 免费无张数限制 + 选完直接修 + 可验证（Aftershoot 本地但 $10/月且选片与修图割裂）。
3. **多方案对比 / 多模型并排**：同一提示让 2–3 个模型（Magpie 多模型 + 思考深度）各出一版，并排对比（各自 diff）+ 选优合并；快照分支。
4. **标注驱动编辑 2.0**：红框换图 → 多色框/编号/箭头/文字批注 → 按标注替换或重绘；适合展板/PPT/海报更新（ti615j 已实证）。
5. **学-评-修闭环**：`best-photo` 六维评分 → 指出问题 → 跳对应教程 → 一键修 → 前后对比（点评 App 不能修，Adobe Learn 英文站外）。
6. **隐私体检报告**：本地检测人脸/证件/车牌/二维码/电话地址/水印 + EXIF/GPS/缩略图清理 → 风险清单 + 一键脱敏 + 报告。

---

## 4. 现有差异化功能的「优化」清单（打磨）

| 项 | 现状 | 优化 | 成本 |
| --- | --- | --- | --- |
| 极简模式 | 有本地规则 chips + 自然语言引导 | 加「一键配方」入口（改字/脱敏/证件照/电商尺寸/去背景）；最近文件；结果对比；更多离线本地规则（裁剪/旋转/尺寸/压缩/水印） | 低 |
| 可验证编辑 | 只在 MCP/内部 | UI 可见：修改记录面板 + AI 回复附 diff 卡片 + 一键回滚 + 导出报告（P0-2） | 低–中 |
| OCR 改字 | 覆盖 + 重画，字体固定 | 字体/字重/颜色/间距/倾斜自动匹配 + 版式保持（P0-1） | 中 |
| 配方/批量 | 6 模板，无验收/权限/报告 | 配方 2.0（assert/权限/审批/报告）+ 20+ 模板 | 中 |
| 滤镜 | 25 款固定 | 支持 `.cube` LUT 导入 + 滤镜包；滤镜调整图层已有 | 低 |
| 教程 | 9 节 + 搜索 | 每节加示例图 + 「试一试」+ 断言自检；新增「AI 修图/可验证编辑」章节 | 低 |
| 英文/国际化 | 中文界面（README 有英文） | 英文 UI + 英文文档/示例（GitHub 开源受众） | 中 |
| Windows | 交叉构建，未实机验证 | GitHub Actions windows-latest + 实机冒烟（P0-5） | 中 |
| PSD 往返 | RGB 8-bit 普通图层、组展平、文字转栅格 | 保留组/文字/蒙版（渐进），提高与 PS 互通 | 高 |
| 性能/包体 | 启动与安装包 | 启动耗时、内存、安装包瘦身、macOS 公证/签名说明 | 中 |
| 发布/传播 | 1.3.1 更新链路已修 | 公开 demo 仓库（6000万→7700万、展板改字、脱敏、批量案例）、README 顶部 GIF、对比表（vs PS/Canva/美图） | 低 |

---

## 5. 90 天路线图

- **第 1–2 周（Quick Wins）**：极简模式一键配方入口；AI 回复附 diff 卡片 + 回滚；教程示例图 + 试一试；官方配方包扩到 20+；`.cube` LUT 导入；英文 UI 起步；Windows CI。
- **第 3–6 周（P0-1 + P0-2）**：智能改字（字体匹配 + 版式保持 + 验收）；Edit Receipt（MCP + UI 修改记录 + 导出报告 + 批量报告）。
- **第 7–10 周（P0-3 + P0-4）**：中文办公图配方 + 电商合规检查器；配方 2.0（assert/权限/审批/报告）+ Agent Skills 包。
- **第 11–12 周（P0-5）**：批量流水线（watch/前后对照/批量回滚/CI）；Windows 实机验证 + 发布 1.4.0。
- **3–6 个月（P1）**：本地模型直连 + 离线生成式编辑；AI 选片升级；多方案/多模型并排；标注驱动 2.0；学-评-修；隐私体检。

**衡量指标**：极简模式「打开照片→说需求→导出」完成率；改字一次成功率（字形相似度/OCR 复检/像素 diff 达标率）；修改报告生成率/回滚率；配方使用与导入导出数；MCP 外部调用量；Windows 测试通过率；GitHub Star / 社区配方数。

---

## 6. 不建议做

通用文生图/图生图/重绘模型竞赛；海量模板素材库；美颜/液化/人像精修；RAW 全解码/照片管理；云相册/云协作 SaaS；移动端优先；继续以「工具数量」作为卖点。

---

## 7. 参考

- 本仓库竞品分析 v1.3：`AI研究/PhotoStudio-竞品分析与差异化建议-2026-12-27.md`（公网：<https://files.hermes-vue.top/competitor-analysis-photostudio-2026-12-27.html>）
- Harness 对比报告：`AI研究/Harness对比-DSH-Codex-Claude-与千问办公-2026-12-27.md`
- PhotoStudio 代码与文档：`PhotoStudio/MCP.md`、`PhotoStudio/README.md`、`PhotoStudio/CHANGELOG.md`（v1.3.1）
- 6000万→7700万 真实改字案例（ti615j）：`PhotoStudio-edit-7700/`（大号拼贴 + 小字行修改）
- vibehw-stack（Agent Skills 做硬件流程的参照）：<https://github.com/makoshan/vibehw-stack>
