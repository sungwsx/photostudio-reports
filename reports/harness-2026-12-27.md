# DSH / Codex / Claude 的 Harness 有何特色？为何同样模型比千问办公效果更好？

> 2026-12-27 · 基于本机 DSH 0.2.3-alpha.4 文档与运行事实、Codex / Claude Code / 千问办公公开资料、arXiv 2608.26218 等整理 · 供产品与个人使用参考

## 0. 结论先行

- **"Agent = 模型 + Harness"**。模型只是大脑；Harness（智能体外壳）决定**模型看到什么、能调用什么工具、失败后如何继续、结果如何验证、记忆如何保留**。**同样权重、同样任务，换 harness 结果能差一倍**：arXiv 2608.26218 用同一个 Qwen3.6-35B-A3B 模型、同一套 harness 的两种配置跑 SWE-bench Verified（169 题、20k 上下文窗口），只改上下文管理与卡死干预，**完全解从 43 → 72，F2PF 从 28% → 49%**；同一套配置对 Devstral / Nemotron / Qwen3.8 也全部提升。所以「同样的模型，DSH / Codex / Claude 感觉更好」首先不是模型差异，而是 **harness 差异**。
- **但别误解千问办公**：千问办公（QwenWork，2026-07-27 官网开放体验，2026-08-03 正式公测）**不是纯聊天**，它也是办公 Agent 平台（钉钉 25 项 IM 能力、Office 交付 PPTX/Word/Excel/HTML、本地文件、浏览器自动化、连接器（1688/小红书）、云定时任务、技能市场/专家套件）。差别不在"有没有 Agent"，而在 **harness 设计取向与任务域**：
  1. **工作对象**：DSH / Codex / Claude 直接操作**真实文件系统、代码仓库、命令行、浏览器、测试**，有 ground truth（exit code、测试结果、diff、截图）；千问办公操作**文档/IM/云盘/连接器**，交付物是一次性产物，**可验证性弱**。
  2. **闭环验证**：编程 harness 的循环是「读 → 改 → 跑测试/构建 → 看结果 → 再改」，错了能自动纠；办公产物（PPT/Word）难以程序化验证，更多是"生成完交给你"。
  3. **上下文工程**：`AGENTS.md` / `CLAUDE.md` 项目规则、skills 按需加载、runtime context 注入（cwd/git/时间/环境）、压缩与续跑、fork 会话——论文证明这一项对同模型成绩影响巨大；千问办公是云会话 + 连接器上下文，缺少项目级、可编程的上下文工程。
  4. **工具粒度与可组合性**：`read / edit / apply_patch / bash / grep / glob / 后台任务 / 子代理 / worktree / MCP` 可自由组合；千问办公是**产品化的连接器 + 固定技能**（浏览器/本地文件/Office 模板），可编程性与组合自由度低。
  5. **长时自治与多 Agent**：DSH 有 goal 自动续跑、todo、后台任务、**房间 + 共享任务板 + 跨 CLI 委派**（本会话 3 个 agent 就是这么协作的）；Claude Code 有 subagents / hooks / worktrees；Codex 有 subagents / cloud tasks / 可恢复会话；千问办公有云定时与技能市场，但**多 Agent 编排、上下文隔离、项目级持久化**弱。
  6. **权限与沙箱**：OS 级沙箱（Seatbelt / bubblewrap+seccomp / Windows 原生）+ 审批模式，让 agent **敢执行真实操作**；这是"效果更好"的隐形前提。
  7. **模型路由与推理强度**：DSH 经 Magpie 可换任意模型并设 reasoning effort（PhotoStudio 这版刚实现"按模型思考深度"）；同一模型不同推理预算结果也不同。
  8. **任务匹配**：工程/研究/可验证任务，编程 harness 优势最大；**办公交付**（钉钉流程、周报、PPT、电商数据、表格）千问办公的模板、连接器、IM 集成、云定时反而更顺手。
- **一句话**：不是"DSH/Codex/Claude 的模型更强"，而是它们给了模型**真实工作台 + 验证回路 + 上下文工程 + 可组合工具 + 多 Agent 编排**；千问办公是**办公域的产品化 Agent**，强在交付模板与生态连接，弱在可验证、可组合与项目级上下文。

---

## 1. 什么是 Harness

- **定义**：Harness 是模型外面那层代码——负责运行循环、提供工具、决定模型每一步看到什么、以及工作如何继续。2026 年的共识是「**Agent = 模型 + Harness**」。
- **八个组成部分**：
  1. **系统提示与工具 schema**：角色、规则、工具描述与参数约束；
  2. **Agent Loop**：推理 → 调工具 → 观察结果 → 继续，直到完成/停止；
  3. **工具集**：文件读写、补丁、命令执行、搜索、网络、浏览器、MCP 连接器；
  4. **上下文管理**：历史压缩/裁剪、按需加载（skills/文件）、记忆注入；
  5. **状态与持久化**：会话日志、恢复/续跑、fork、记忆/召回；
  6. **验证与反馈**：测试、构建、diff、截图、断言、回滚；
  7. **权限与沙箱**：允许什么、何时要审批、隔离边界；
  8. **编排与扩展**：子代理、多 Agent、任务板、定时/目标循环、skills/plugins/hooks/MCP。
- **同模型差异的实测证据**：arXiv 2608.26218《Same Model, Different Harness: Different Coding-Agent Results》在同一 harness（Yuj）上只切换配置：对照组把完整对话按时间顺序给模型、窗口满就停；实验组保留完整记录但**机械裁剪旧工具结果**（按年龄半衰）、**检测重复/卡死并干预**、加少量命令保护。结果（Qwen3.6-35B-A3B，4-bit，本地 llama-server，20,480 上下文，169 题 SWE-bench Verified，480s 预算）：
  - **完全解：43 → 72**（McNemar p<0.0001）；**F2PF：28% → 49%**；
  - SWE-bench Pro：F2PF 15% → 33%，完全解 31 → 72；FeatureBench：11% → 20%；
  - 同一冻结配置对 Devstral（F2PF 17.2→36.8）、Nemotron（12.0→18.3）、Qwen3.8（20.4→35.3）同样提升；
  - 上下文足够大（262k）时 Verified/Pro 的提升基本消失 → **harness 在长任务、上下文紧张时价值最大**。
  - 论文结论：**评测应把模型和 harness 当成一个 solver**，同名模型在不同 harness 下是两个不同的 solver。

---

## 2. 三家 Harness 的特色

| 维度 | **DSH（DeepSeek Harness）** | **Codex（OpenAI）** | **Claude Code（Anthropic）** |
| --- | --- | --- | --- |
| 形态 | 开源（MIT，TypeScript，本机 0.2.3-alpha.4），Web / Desktop / CLI / headless / ACP / SDK（TS+Python） | 开源 CLI + 云任务；另通过 OpenAI Agents API 提供**托管 Codex harness**（sessions/MCP/subagents/sandboxes，2026-09 公测） | CLI + IDE 扩展 + 远程/Cowork 会话 + Agent SDK |
| 架构 | **一切皆插件**（Cordis）：模型适配器、工具注册表、会话日志、agent loop、沙箱、存储、调度、UI 都是插件，可按 profile/bundle/patch 层替换重组；能力 seam（文件系统/进程可整体指向远程沙箱） | 模型 + 工具 + OS 沙箱；配置/规则围绕 `AGENTS.md` | 模型 + 工具 + hooks/skills/plugins 生态 |
| 沙箱/权限 | 沙箱与审批策略（base bundle 提供），可配权限模式 | **OS 原生沙箱**：macOS Seatbelt、Linux bubblewrap+seccomp、Windows 原生；审批模式（read-only / auto / full 等） | 权限模式（Manual 逐步问、auto 由分类器审、等）；plan mode |
| 项目规则/记忆 | `AGENTS.md` + 运行时上下文注入 + 技能目录 + memory/recall 账本 + 会话日志可回放 | `AGENTS.md`（含嵌套） | `CLAUDE.md`（嵌套目录自动发现）+ 记忆 |
| 技能/扩展 | Skills（按需加载）、MCP（stdio/HTTP）、插件市场/组合包、cordis_inspect、自定义工具 | Skills、MCP、hooks、plugins | **Skills、Subagents、Hooks、MCP、plugins**（生态最成熟之一） |
| 工具面 | bash（含后台任务）、read/write/edit/apply_patch、glob/grep、web_search/fetch、浏览器、subagent/workflow、MCP、ask_user_question、present/ui_present、todo、goals、schedule、worktree、peers/rooms/task board、plugin_manager 等 | shell/补丁/搜索/浏览器、MCP、子代理、云任务、code review | Read/Write/Edit/Bash/Glob/Grep/Task/WebFetch/WebSearch、MCP、后台任务、worktree |
| 多 Agent/编排 | **Agent Teams + 共享任务板**；`subagent` 可跨产品委派（Claude/Codex/ZCode/Hermes/OpenCode/WorkBuddy 等）；**房间（room）+ 看板（task board）+ peers 消息**；goals 自动续跑；定时任务 | 子代理、并行 cloud tasks、可恢复会话 | Subagents、hooks、worktrees、远程会话 |
| 模型/推理 | 多 provider（本机经 Magpie 网关），按模型设 reasoning effort；可自由换模型 | OpenAI 模型族（model tiers） | Claude 模型族（effort/thinking 档位） |
| 上下文管理 | 会话日志为唯一事实源（"模型可见即已记录"）；压缩摘要、重建系统头、fork/resume、运行时上下文对账 | 会话恢复、compaction | compaction、记忆、plan mode |
| 最突出的特色 | **插件化最彻底**（loop/模型/工具/沙箱/UI 全可换）+ **多 Agent 房间/看板协作** + **跨 CLI 委派** + 模型自由 | **OS 级沙箱最硬核** + 云任务 + 托管 harness（Agents API） | **CLAUDE.md/Skills/Hooks/权限分类器/插件生态最成熟**，企业采用广 |
| 本会话实证 | 3 个 agent（dsh / claude / codex）通过房间 + 看板协作，给 PhotoStudio 完成 v1.2 / v1.3 三个需求 + 思考深度 + 发布 v1.3.1：改代码、跑 selftest **397/397**、E2E（39/39、25/25、21/21、31/31 等）、打包、Release、真实更新下载验收 | 草莓负责发布与独立复核、写 updater/更新链路 | 芒果负责教程/思考深度 + 两轮独立复核（含竞品素材） |

**三家共同点**：本地真实环境 + 文件/命令工具 + 项目规则文件 + 上下文压缩/恢复 + 子代理 + MCP + 技能 + 权限沙箱 + 验证回路。**这也是"效果更好"的共同来源。**

---

## 3. 千问办公（QwenWork）到底是什么

- **定位**：阿里 2026-07-27 官网开放体验、2026-08-03 正式公测的一站式 AI 办公平台（整合 QoderWork、悟空、MuleRun），"不止于对话，更注重交付"。
- **能力**：
  - **钉钉/企业 IM**：25 项企业 IM 能力（群聊/消息总结、待办提取、周报、日程会议、考勤审批、文档知识库、邮件等）；
  - **Office 交付**：PPTX / Word / Excel / HTML 网页（可继续编辑），数据分析报告、代码、图片/音视频；
  - **本地文件**（桌面端可读写授权文件夹、保存回原路径）、**浏览器自动化**；
  - **专业数据源/连接器**：1688 电商后台、小红书等；
  - **云定时任务**（无需本机开机，结果推钉钉）；
  - **技能市场与专家套件**（HR/律师/财务/电商/教师/投研等岗位）；
  - 多端：网页、macOS/Windows/Linux/HarmonyOS 客户端、钉钉入口；个人版免费 / ¥78/月 / ¥158/月（积分制）。
- **所以它也是 Agent 平台**，不是纯聊天。它的强项是**办公域的产品化交付与生态连接**（钉钉、Office、电商数据、模板、云定时、多端），而不是"通用可编程工作台"。

---

## 4. 为什么同样模型，DSH / Codex / Claude 感觉效果更好

| 机制 | DSH / Codex / Claude 的做法 | 千问办公的差异 | 为什么影响结果 |
| --- | --- | --- | --- |
| ① 真实工作对象 + ground truth | 直接在文件系统/仓库/命令行/浏览器里干活，结果是文件、diff、exit code、测试报告 | 主要面向文档/IM/云盘/连接器，产物是 PPT/Word/网页等交付物 | 有客观反馈就能自我纠错；没有反馈只能"一次成型" |
| ② 闭环验证 | 跑测试、构建、selftest、E2E、截图、断言、diff、回滚 | 交付物抽检、人工检查为主 | 错了能改 = 质量上限高得多（论文里"闭环 harness"提升巨大） |
| ③ 上下文工程 | AGENTS.md/CLAUDE.md、skills 按需加载、runtime context 注入、压缩/续跑/fork | 云会话 + 连接器上下文；缺少项目级、可编程上下文 | 同模型在上下文管理不同的 harness 里成绩差 1.7 倍（论文） |
| ④ 工具粒度与可组合性 | read/edit/apply_patch/bash/grep/glob/后台任务/子代理/worktree/MCP 自由组合 | 产品化连接器 + 固定技能（浏览器/本地文件/Office 生成） | 可组合 → 能解没预设过的任务；固定技能 → 只能做产品设计过的场景 |
| ⑤ 长时自治与多 Agent | goals 自动续跑、todo、后台任务、子代理、房间+任务板+peers、worktree、定时 | 云定时 + 技能市场，多 Agent 编排/上下文隔离弱 | 长任务不中断、可并行、可分工、可隔离污染 |
| ⑥ 权限与沙箱 | OS 级沙箱 + 审批模式，敢执行真实操作 | 产品内确认机制，偏保守 | 能安全地"真干活"而不是"只给建议" |
| ⑦ 模型路由与推理强度 | DSH 可经 Magpie 换任意模型、设 reasoning effort；Codex/Claude 有 model tiers/effort | 主要绑定 Qwen 模型族 | 同一模型不同推理预算/路由，结果也不同 |
| ⑧ 记忆与技能沉淀 | AGENTS.md、skills、memory/recall、配方；越用越顺手 | 技能市场/专家套件（产品化） | 经验可复用，减少重复犯错 |
| ⑨ 系统提示与工程细节 | 工具 schema、错误处理、重试、上下文压缩、日志回放 | 产品化封装，用户不可控 | 细节决定长任务的稳定性 |

**但也要说清楚"同样模型"的两种含义**：
- 如果指**把同一个模型（如 Qwen / DeepSeek）接到不同 harness**：差异几乎全部来自 harness（论文已证明）；DSH 还能经 Magpie 自由换模型 + 调思考深度。
- 如果指**千问办公里也是 Qwen4-Max，DSH 里也是 Qwen 系**：还叠加"任务匹配度"——工程/研究/可验证任务，编程 harness 明显更强；办公交付任务，千问办公的模板、钉钉连接器、云定时更顺手。

---

## 5. 什么时候千问办公反而更好

- 任务本身就是**办公交付**：周报/PPT/Word/Excel/网页、会议纪要、钉钉审批/日程/群聊信息、电商后台/小红书数据、定时报表；
- 使用者是**非技术办公人群**，不想装环境、不想写配置、不需要"跑测试"；
- 需要**企业 IM/组织权限/连接器/云定时/多端**（钉钉入口、手机、网页）；
- 需要**模板与专家套件**快速出活（HR/财务/法务/电商/教师等）。

## 6. 对 PhotoStudio 的启示

PhotoStudio 给内置 AI 助手做的正是"harness 思维"的最小版：**真实工具（39 个画布工具）+ 可验证编辑（snapshot / diff / assert / rollback）+ 审批 + 整轮撤销 + 思考深度 + MCP（55 工具）**。竞品分析里的 P0 建议（可验证交付包、本地模型直连、配方/批量、对话→配方→批量、电商主图合规）本质都是把"harness 的验证与编排能力"产品化。对个人：**工程/研究/可验证任务用 DSH / Codex / Claude；办公交付（钉钉/PPT/表格）用千问办公；两者通过文件 / MCP / 配方衔接**，而不是二选一。

---

## 7. 参考来源

- arXiv 2608.26218《Same Model, Different Harness: Different Coding-Agent Results》：<https://arxiv.org/html/2608.26218>
- "What Is an Agent Harness? Same Model, Two Harnesses, Tested"：<https://spectrumailab.com/blog/what-is-an-agent-harness-2026>
- "The Same Model, Three Agents: Why the Harness..."：<https://dev.to/danielsamfdo/the-same-model-three-agents-why-the-harness-not-the-model-decides-what-your-ai-can-do-4c6k>
- DSH 架构文档（一切皆插件 / Cordis / seam / 会话日志）：<https://raw.githubusercontent.com/deepseek-ai/deepseek-harness/master/docs/architecture.zh.md>
- DeepSeek Harness 官网：<https://deepseek.com/harness/zh/>
- Codex 指南（沙箱、AGENTS.md、MCP）：<https://blakecrosley.com/guides/codex> · <https://codex-harness-en.vercel.app/>
- OpenAI Agents API 托管 Codex harness（sessions/MCP/subagents/sandboxes）：<https://aitamer.news/posts/openai-agents-api-public-beta/>
- Claude Code 自定义（CLAUDE.md / Skills / Subagents）：<https://alexop.dev/posts/claude-code-customization-guide-claudemd-skills-subagents/> · 权限模式：<https://code.claude.com/docs/en/permission-modes>
- Harness 生态综述：<https://anthonywest.co.uk/research/agent-harness-landscape-2026> · <https://ofox.io/blog/best-ai-coding-agent-harness-model-pairing-2026/>
- 千问办公 QwenWork 体验（25 项 IM、Office、本地文件、浏览器自动化、云定时、技能市场）：<https://www.uied.cn/posts/921473> · <https://qwenwork.cn/> · <https://developer.aliyun.com/article/1801671>
- 千问办公 2026-08-03 开启公测（新华网）：<http://www.xinhuanet.com/tech/20260804/9735997ec1ce4738a74d8ea933b9ec0d/c.html>
