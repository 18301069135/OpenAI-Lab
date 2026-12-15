# 首批项目清单与本地运行计划

建立日期：2026-12-15

## 一、首批目标

首批不追求把项目全部下载，而是用 10 个代表性项目跑通五类能力：

1. AI 如何接收任务、使用工具并持续完成工作。
2. AI 如何参与软件开发和自动化测试。
3. AI 如何构建可操作的业务应用。
4. AI 应用如何评测、观察和控制风险。
5. 哪些能力可以在本地运行，哪些必须调用云端模型/API。

首批完成后，再决定是否深入研究其余项目。每个项目都必须形成实际运行记录，不能只看 README 就标记为已运行。

## 二、首批 10 个项目

### A. AI 工作空间与开发协作

| 顺序 | 项目 | 官方仓库 | 为什么首批研究 | 本地运行/费用判断 | 重点观察 |
|---|---|---|---|---|---|
| 1 | Codex CLI | [openai/codex](https://github.com/openai/codex) | 已有 Codex 使用基础，先把它作为 AI 编程和执行任务的对照基线 | 用户已有使用环境；不重复安装。实际模型使用取决于登录方式和账户 | 任务理解、计划、工具调用、文件修改、命令执行、权限确认、测试和交付 |
| 2 | Codex Plugins | [openai/plugins](https://github.com/openai/plugins) | 研究如何把 Skills、MCP、命令、Hook 等能力组合成可复用插件 | 可在现有 Codex 环境中研究和试用；具体插件可能需要对应外部服务账号/API | 插件目录结构、清单文件、技能组织、MCP 配置、插件分发和版本管理 |
| 3 | Symphony | [openai/symphony](https://github.com/openai/symphony) | 研究从“人盯着 AI 写代码”转向“人管理任务、多个 AI 自主执行”的工作方式 | 实验性参考实现；仓库提供 Elixir 实现，先阅读 SPEC 和运行说明。只在可信测试仓库尝试 | 任务看板、任务领取、独立执行环境、并行 Agent、完成证据、PR 审核和人工验收 |

**特别说明：** Symphony 的官方 README 明确称其为工程预览，仅建议在可信环境中测试。首轮先研究设计和运行条件，不接入真实业务仓库或生产任务。

### B. 会话观察与 AI 执行过程

| 顺序 | 项目 | 官方仓库 | 为什么首批研究 | 本地运行/费用判断 | 重点观察 |
|---|---|---|---|---|---|
| 4 | Euphony | [openai/euphony](https://github.com/openai/euphony) | 可以查看 Harmony 对话和 Codex 会话记录，适合研究 AI 到底执行了什么 | 有浏览器独立应用，可读取本地 JSON/JSONL 文件；基础查看不需要 API Key，翻译功能才需要 | 对话结构、工具调用、执行事件、Token、会话时间线、筛选和 Vue 集成方式 |

### C. 智能体开发与业务应用

| 顺序 | 项目 | 官方仓库 | 为什么首批研究 | 本地运行/费用判断 | 重点观察 |
|---|---|---|---|---|---|
| 5 | Agents SDK Python | [openai/openai-agents-python](https://github.com/openai/openai-agents-python) | 研究主子智能体、工具调用、任务交接、人工参与和执行跟踪 | Python 3.10+；示例需要配置模型服务 API Key。SDK 声明支持 OpenAI 接口及多种其他模型提供方 | Agent、Tools、Handoffs、Guardrails、Sessions、Tracing、Sandbox 和 Human-in-the-loop |
| 6 | ChatKit Advanced Samples | [openai/openai-chatkit-advanced-samples](https://github.com/openai/openai-chatkit-advanced-samples) | 一套示例里包含客服、新闻检索和地铁地图等业务交互，适合研究业务助手界面 | FastAPI + Vite/React；需要 Python 工具链、uv、Node/npm 和 API Key，调用模型会产生费用 | 后端工具如何查业务数据、前端如何呈现地图/选择器/业务卡片、前后端如何交换状态 |
| 7 | Testing Agent Demo | [openai/openai-testing-agent-demo](https://github.com/openai/openai-testing-agent-demo) | 研究 AI 能否像测试人员一样操作页面、执行测试步骤并观察结果 | Next.js + Node 服务 + Playwright + 示例商城；需要 API Key，模型调用会产生费用 | 测试用例如何提供、AI 如何操作浏览器、如何判断成功失败、如何保留测试证据 |

**业务研究重点：** ChatKit 示例里的 Customer Support 和 Metro Map 优先体验。不要只看聊天窗口，要观察 AI 如何查询数据、改变业务状态、调用工具以及把结果展示成可操作界面。

**安全限制：** Testing Agent 使用的 Computer Use 能力处于预览阶段。只在自带的示例商城和虚构数据中测试，不要用于真实登录账号、生产系统或高风险业务。

### D. 测评与安全治理

| 顺序 | 项目 | 官方仓库 | 为什么首批研究 | 本地运行/费用判断 | 重点观察 |
|---|---|---|---|---|---|
| 8 | Evals | [openai/evals](https://github.com/openai/evals) | 研究如何建立测试数据、评测标准和自动评分，支撑智能体测评中心 | Python 3.9+；需要 API Key，运行评测会产生费用；评测数据仓库使用 Git LFS | 数据集组织、测试任务、评分器、结果汇总、回归比较和自定义评测 |
| 9 | Guardrails Python | [openai/openai-guardrails-python](https://github.com/openai/openai-guardrails-python) | 研究输入输出检查、敏感内容拦截和 AI 应用安全控制 | Python 3.11+；当前为 Preview，示例需要 API Key；PII 检查需额外安装 spaCy 模型 | 检查项配置、触发拦截、异常处理、输入输出校验和与 Agents SDK 的结合 |

**特别说明：** Evals 是评测框架和评测样例仓库，不是开箱即用的可视化测评平台。研究时重点看如何定义测试集、评分和回归比较，再判断哪些机制值得用于自己的测评中心。

### E. 本地隐私保护

| 顺序 | 项目 | 官方仓库 | 为什么首批研究 | 本地运行/费用判断 | 重点观察 |
|---|---|---|---|---|---|
| 10 | Privacy Filter | [openai/privacy-filter](https://github.com/openai/privacy-filter) | 研究本地识别和遮盖文本中的个人敏感信息，适合企业数据进入 AI 前的保护 | 官方说明模型约 1.5B 参数、约 50M 激活参数，可在笔记本或浏览器运行；支持 CPU/GPU，首次需准备模型权重 | 本地部署、识别准确率、误报漏报、长文本处理、脱敏前后结果和吞吐量 |

## 三、第二批候选（首批完成后再启动）

| 项目 | 官方仓库 | 后续研究价值 | 暂缓原因 |
|---|---|---|---|
| Customer Service Agents Demo | [openai/openai-cs-agents-demo](https://github.com/openai/openai-cs-agents-demo) | 对比另一种客服多智能体编排和界面实现 | 与 ChatKit Advanced Samples 的客服示例有部分重叠，先跑一个再比较 |
| Whisper | [openai/whisper](https://github.com/openai/whisper) | 本地语音识别、录音转写和语音测试数据准备 | 语音专项，首批先把主链路跑通 |
| Realtime Console | [openai/openai-realtime-console](https://github.com/openai/openai-realtime-console) | 实时语音、WebRTC、事件查看和调试 | 需要实时 API Key，单独安排语音专项 |
| GPT-OSS | [openai/gpt-oss](https://github.com/openai/gpt-oss) | 开放权重模型本地部署、推理和工具使用 | 需要独立评估模型文件、推理框架和运行成本，不与应用框架混在第一轮 |

## 四、旧 Skills 仓库说明

[openai/skills](https://github.com/openai/skills) 已在 README 中标记为 deprecated（已弃用），并明确建议转向 [openai/plugins](https://github.com/openai/plugins) 和 Codex 插件开发指南。

因此：
- 不把旧 Skills 仓库列为首批安装目标。
- 旧仓库保留在总清单中，仅作为历史资料。
- 新的技能组织、插件清单、MCP 配置和分发机制，以 Plugins 仓库为研究入口。

## 五、建议的设备分工

| 设备 | 首批任务 | 原因 |
|---|---|---|
| MacBook Pro M5 128GB | Privacy Filter；后续 Whisper、GPT-OSS；Euphony 本地会话文件查看 | 适合本地模型、语音和较大内存实验 |
| Windows 11 开发机 | ChatKit Advanced Samples、Testing Agent Demo、Agents SDK、Evals、Guardrails | 便于结合现有 Java/Vue 开发工作流，运行前端、后端和浏览器测试 |
| 两台设备均可 | Codex、Plugins、Symphony（仅测试仓库） | 主要研究工具使用、任务流程和工程协作方式 |

实际运行前仍需逐项核对系统版本、依赖和硬件要求；设备分工是建议，不是已验证的兼容性结论。

## 六、执行顺序与费用控制

1. 先研究现有 Codex 和 Plugins，不重复安装已经可用的软件。
2. 运行 Euphony，先用公开样例或脱敏后的本地会话文件观察执行过程。
3. 运行 Privacy Filter，优先验证本地脱敏，不调用云端模型。
4. 运行 Agents SDK 和 ChatKit 示例，先做最小请求，确认 API 费用。
5. 运行 Testing Agent，只测试示例商城。
6. 运行 Evals 和 Guardrails，先用少量测试数据验证流程，再扩大测试集。
7. 最后评估 Symphony 的 Elixir 参考实现，只在独立测试仓库中尝试。

所有 API 项目先设置费用上限或小规模测试，不要一开始批量运行数据集。不要把真实财政、财务或客户数据上传到实验项目。

## 七、每个项目的完成标准

一个项目只有满足以下条件，才允许在总清单中标记为“已验证”：

- [ ] 官方仓库、Commit 和许可证已记录。
- [ ] 本地环境和依赖版本已记录。
- [ ] 按官方步骤成功启动，或记录清楚阻塞原因。
- [ ] 至少完成一个正常场景、一个异常/边界场景。
- [ ] 留下真实运行结果、日志或非敏感截图。
- [ ] 找到关键源码入口，说明核心流程。
- [ ] 记录 API、模型、硬件和费用要求。
- [ ] 写出值得借鉴的设计和不适合照搬的部分。
- [ ] 完成中文研究报告和运行实验记录。

**首批最终交付：** 10 份项目研究报告、10 份运行实验记录，以及一份“哪些能力值得沉淀到 AI-Workspace”的综合分析。
