# OpenAI 项目研究总清单

核对日期：2026-12-15

## 说明

以下 51 个仓库均已通过 GitHub API 确认存在，仓库路径位于 openai 组织下。仓库存在不代表已安装运行，也不代表由 AI 编写。优先级是本实验室的研究安排，不是 OpenAI 官方评级。

许可证、NOTICE、第三方依赖、模型权重和数据集许可必须逐项目核对。GitHub 元数据未识别许可证时，不得推断可以自由使用。

初始状态：**已核实仓库，待运行**。

优先级：**P0** 优先运行；**P1** 第二轮研究；**P2** 专项技术储备。

维护状态按 2026-12-15 的最近代码提交核查：**活跃**（最近 30 天有代码提交）、**低频维护**（31—180 天有代码提交）、**历史参考**（超过 180 天未见代码提交，或已被新项目替代）、**已归档**（GitHub 明确归档）、**待核查**（尚未逐项核实）。维护状态不是永久结论，准备下载或运行前必须重新核查。

## 01. 个人 AI 工作空间与自动化

| ID | 项目 | 官方仓库 | 研究重点 | 优先级 | 维护状态（2026-12-15） |
|---|---|---|---|---|
| 01 | Symphony | [openai/symphony](https://github.com/openai/symphony) | 将项目任务转为隔离的自主编程执行流程 | P0 | 低频维护 |
| 02 | Codex | [openai/codex](https://github.com/openai/codex) | 终端编程智能体、工具使用和执行机制 | P0 | 活跃 |
| 03 | Skills（已弃用） | [openai/skills](https://github.com/openai/skills) | 旧版技能目录，仅作历史参考；当前技能/插件示例以 openai/plugins 为准 | P2 | 历史参考 |
| 04 | Plugins | [openai/plugins](https://github.com/openai/plugins) | Codex 插件示例与能力扩展 | P1 | 活跃 |
| 05 | OpenAI CLI | [openai/openai-cli](https://github.com/openai/openai-cli) | 命令行使用 Responses、结构化输出、图片和语音能力 | P1 | 待核查 |
| 06 | Tunnel Client | [openai/tunnel-client](https://github.com/openai/tunnel-client) | 将私有或本机 MCP 服务安全连接到外部 AI 服务 | P0 | 待核查 |
| 07 | MCP Extensions | [openai/mcp-extensions](https://github.com/openai/mcp-extensions) | 将扩展能力构建为 ChatGPT 原生体验 | P1 | 待核查 |
| 08 | Codex Action | [openai/codex-action](https://github.com/openai/codex-action) | 在 GitHub Actions 工作流中调用 Codex | P1 | 待核查 |
| 09 | CUA Sample App | [openai/openai-cua-sample-app](https://github.com/openai/openai-cua-sample-app) | 通过 API 让 AI 操作计算机环境 | P0 | 低频维护 |

## 02. 程序员、软件架构与开发工具

| ID | 项目 | 官方仓库 | 研究重点 | 优先级 | 维护状态（2026-12-15） |
|---|---|---|---|---|
| 10 | Codex Security | [openai/codex-security](https://github.com/openai/codex-security) | 代码漏洞发现、验证和修复建议 | P0 | 待核查 |
| 11 | Testing Agent Demo | [openai/openai-testing-agent-demo](https://github.com/openai/openai-testing-agent-demo) | AI 操作网页并执行 UI 测试 | P0 | 历史参考 |
| 12 | Agents SDK Python | [openai/openai-agents-python](https://github.com/openai/openai-agents-python) | Python 多智能体、工具调用、交接和执行跟踪 | P0 | 活跃 |
| 13 | Agents SDK JS | [openai/openai-agents-js](https://github.com/openai/openai-agents-js) | TypeScript 多智能体及语音智能体开发 | P1 | 待核查 |
| 14 | OpenAI Java | [openai/openai-java](https://github.com/openai/openai-java) | Java 服务集成 OpenAI API | P1 | 待核查 |
| 15 | OpenAI Python | [openai/openai-python](https://github.com/openai/openai-python) | Python 官方 API 客户端 | P2 | 待核查 |
| 16 | OpenAI Node | [openai/openai-node](https://github.com/openai/openai-node) | JavaScript/TypeScript 官方 API 客户端 | P2 | 待核查 |
| 17 | Fence | [openai/fence](https://github.com/openai/fence) | CI 环境网络边界与安全控制 | P1 | 待核查 |
| 18 | Snap-O | [openai/snap-o](https://github.com/openai/snap-o) | macOS 上 Android 应用截图、录屏和网络调试 | P1 | 待核查 |
| 19 | OpenAI OpenAPI | [openai/openai-openapi](https://github.com/openai/openai-openapi) | OpenAI API 的 OpenAPI 接口定义 | P2 | 待核查 |

## 03. 业务智能体与企业应用

| ID | 项目 | 官方仓库 | 研究重点 | 优先级 | 维护状态（2026-12-15） |
|---|---|---|---|---|
| 20 | ChatKit Advanced Samples | [openai/openai-chatkit-advanced-samples](https://github.com/openai/openai-chatkit-advanced-samples) | 多种业务助手示例、工具与前端交互 | P0 | 低频维护 |
| 21 | ChatKit Starter App | [openai/openai-chatkit-starter-app](https://github.com/openai/openai-chatkit-starter-app) | ChatKit 与 Agent Builder 起步应用 | P1 | 待核查 |
| 22 | CS Agents Demo | [openai/openai-cs-agents-demo](https://github.com/openai/openai-cs-agents-demo) | 客户服务场景中的多智能体协作 | P0 | 待核查 |
| 23 | Support Agent Demo | [openai/openai-support-agent-demo](https://github.com/openai/openai-support-agent-demo) | 客服界面、Responses API 和文件检索 | P0 | 待核查 |
| 24 | Realtime Agents | [openai/openai-realtime-agents](https://github.com/openai/openai-realtime-agents) | 实时语音智能体、工具调用和任务交接 | P0 | 待核查 |
| 25 | Apps SDK Examples | [openai/openai-apps-sdk-examples](https://github.com/openai/openai-apps-sdk-examples) | 在 ChatGPT 中构建可交互应用 | P0 | 待核查 |
| 26 | Responses Starter App | [openai/openai-responses-starter-app](https://github.com/openai/openai-responses-starter-app) | 基于 Responses API 构建应用 | P1 | 待核查 |
| 27 | ChatKit JS | [openai/chatkit-js](https://github.com/openai/chatkit-js) | ChatKit 前端组件与交互机制 | P1 | 待核查 |
| 28 | ChatKit Python | [openai/chatkit-python](https://github.com/openai/chatkit-python) | ChatKit 自定义后端开发 | P1 | 待核查 |
| 29 | OpenAI Cookbook | [openai/openai-cookbook](https://github.com/openai/openai-cookbook) | API 应用案例、教程和实现模式 | P0 | 待核查 |

## 04. 评测、监控与安全

| ID | 项目 | 官方仓库 | 研究重点 | 优先级 | 维护状态（2026-12-15） |
|---|---|---|---|---|
| 30 | Evals | [openai/evals](https://github.com/openai/evals) | 大模型和 AI 系统评测框架与基准 | P0 | 历史参考 |
| 31 | Simple Evals | [openai/simple-evals](https://github.com/openai/simple-evals) | 轻量评测实现和评分方式 | P1 | 待核查 |
| 32 | MLE Bench | [openai/mle-bench](https://github.com/openai/mle-bench) | 衡量 AI Agent 完成机器学习工程任务的能力 | P1 | 待核查 |
| 33 | Guardrails Python | [openai/openai-guardrails-python](https://github.com/openai/openai-guardrails-python) | 输入输出风险检查和安全控制 | P0 | 活跃 |
| 34 | Guardrails JS | [openai/openai-guardrails-js](https://github.com/openai/openai-guardrails-js) | JavaScript/TypeScript 安全控制 | P1 | 待核查 |
| 35 | Euphony | [openai/euphony](https://github.com/openai/euphony) | 在浏览器中可视化 Harmony 对话数据和 Codex 会话 | P0 | 历史参考 |
| 36 | Privacy Filter | [openai/privacy-filter](https://github.com/openai/privacy-filter) | 识别和过滤文本中的个人隐私信息 | P0 | 历史参考 |
| 37 | GPT-OSS Safeguard | [openai/gpt-oss-safeguard](https://github.com/openai/gpt-oss-safeguard) | 开放权重模型用于安全策略判断 | P1 | 待核查 |

## 05. 语音、视频与创意交互

| ID | 项目 | 官方仓库 | 研究重点 | 优先级 | 维护状态（2026-12-15） |
|---|---|---|---|---|
| 38 | OpenAI.fm | [openai/openai-fm](https://github.com/openai/openai-fm) | Speech API 语音生成演示 | P1 | 待核查 |
| 39 | Realtime Console | [openai/openai-realtime-console](https://github.com/openai/openai-realtime-console) | 实时语音 API 构建、检查和调试界面 | P0 | 待核查 |
| 40 | Realtime Solar System | [openai/openai-realtime-solar-system](https://github.com/openai/openai-realtime-solar-system) | 用语音和工具调用控制三维场景 | P0 | 待核查 |
| 41 | Sora Sample App | [openai/openai-sora-sample-app](https://github.com/openai/openai-sora-sample-app) | Video API/Sora 视频生成应用示例 | P1 | 待核查 |
| 42 | Whisper | [openai/whisper](https://github.com/openai/whisper) | 本地语音识别、多语言转写和翻译 | P0 | 待核查 |
| 43 | CLIP | [openai/CLIP](https://github.com/openai/CLIP) | 图片与文本语义匹配、图像检索 | P1 | 待核查 |

## 06. 模型与基础研究

| ID | 项目 | 官方仓库 | 研究重点 | 优先级 | 维护状态（2026-12-15） |
|---|---|---|---|---|
| 44 | GPT-OSS | [openai/gpt-oss](https://github.com/openai/gpt-oss) | gpt-oss-20b/120b 开放权重模型及部署资料 | P0 | 待核查 |
| 45 | Harmony | [openai/harmony](https://github.com/openai/harmony) | Harmony 消息格式及相关渲染工具 | P1 | 待核查 |
| 46 | Tiktoken | [openai/tiktoken](https://github.com/openai/tiktoken) | BPE Tokenizer、文本 Token 计算 | P2 | 待核查 |
| 47 | Parameter Golf | [openai/parameter-golf](https://github.com/openai/parameter-golf) | 16MB 模型体积限制下的小型语言模型训练实验 | P1 | 待核查 |

## 07. 基础设施与运行环境

| ID | 项目 | 官方仓库 | 研究重点 | 优先级 | 维护状态（2026-12-15） |
|---|---|---|---|---|
| 48 | Orchard | [openai/orchard](https://github.com/openai/orchard) | 在 Apple Silicon 机器集群上编排 Tart 虚拟机 | P1 | 待核查 |
| 49 | Tart | [openai/tart](https://github.com/openai/tart) | Apple Silicon 上运行 macOS/Linux 虚拟机 | P1 | 待核查 |
| 50 | Tart Guest Agent | [openai/tart-guest-agent](https://github.com/openai/tart-guest-agent) | Tart 虚拟机内部的来宾代理 | P2 | 待核查 |
| 51 | Terraform Provider OpenAI | [openai/terraform-provider-openai](https://github.com/openai/terraform-provider-openai) | 通过 Terraform 配置管理 OpenAI 平台资源 | P2 | 待核查 |

## 08. 不计入 51 个仓库的外部研究资料

| 名称 | 类型 | 研究价值 | 链接 |
|---|---|---|---|
| Harness Engineering | OpenAI 官方工程实践文章 | 研究 AI 优先的软件工程组织方式 | [官方文章](https://openai.com/index/harness-engineering/) |
| Pando | OpenAI 内部工程案例 | 研究 Git 基础设施与 AI 辅助开发 | [官方文章](https://openai.com/index/scaling-git-at-openai/) |
| OpenAI Showcase | AI 创作作品展示 | 观察 AI 生成的软件、游戏和交互作品 | [官方 Showcase](https://developers.openai.com/showcase) |
| Runme | 第三方开源项目 | 可执行文档、开发工作流与知识沉淀 | [runmedev/web](https://github.com/runmedev/web) |

## 首轮建议运行顺序

1. Symphony
2. Codex
3. ChatKit Advanced Samples
4. CS Agents Demo
5. Support Agent Demo
6. Testing Agent Demo
7. Realtime Solar System
8. Euphony
9. Privacy Filter
10. Whisper
11. GPT-OSS
12. Snap-O（先核对 macOS 版本要求）

## 每个项目研究后补充

具体版本/Commit、实际运行系统及硬件、安装步骤与启动命令、API/模型费用、真实操作记录、核心功能截图或日志、关键源码入口、AI 编写证据、许可证和第三方依赖检查、值得借鉴的设计与限制。
