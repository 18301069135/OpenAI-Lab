# 项目维护状态核查

核查日期：2026-12-15  
数据来源：GitHub 官方仓库 API 的仓库状态、最近一次代码提交和最近一次 Release。  
注意：这里记录的是核查快照，不承诺项目未来持续维护。

## 一、状态定义

| 状态 | 本清单判定规则 | 研究处理 |
|---|---|---|
| 活跃 | 最近 30 天内有代码提交 | 可优先研究，但运行前仍检查版本和依赖 |
| 低频维护 | 最近一次代码提交距今 31—180 天 | 可以研究；先固定 Commit，确认依赖和文档是否仍适用 |
| 历史参考 | 超过 180 天未见代码提交，或已被更新项目替代 | 只在研究价值明确时运行；不要作为新系统的默认技术依赖 |
| 已归档 | GitHub 仓库 archived=true | 不作为新项目选型；仅用于历史研究 |
| 待核查 | 尚未按本规则检查 | 不安排下载运行，先完成状态核查 |

**特别注意：**
- GitHub 的 `updated_at` 可能因 Issue、Pull Request 或其他活动变化，不等于代码持续更新。本表以最近一次代码提交日期为主。
- 有新提交不代表项目成熟；没有新提交也不代表项目完全不能运行。
- 示例项目、预览项目、SDK、正式产品不能使用同一套成熟度标准。
- “活跃”只是截至核查日的观察结果，不是 OpenAI 的维护承诺。
- 每次准备下载、升级或投入二次开发前，重新核对仓库是否归档、最近提交、Release、README、许可证和安全公告。

## 二、首批项目维护状态（2026-12-15）

| 首批顺序 | 项目 | 官方仓库 | 最近代码提交 | 最近 Release | 状态 | 研究处理 |
|---|---|---|---|---|---|---|
| 1 | Codex CLI | [openai/codex](https://github.com/openai/codex) | 2026-12-15 | rust-v0.179.0-alpha.3（2026-12-15，预发布） | 活跃 | 重点研究；不重复安装现有 Codex，固定版本观察 |
| 2 | Codex Plugins | [openai/plugins](https://github.com/openai/plugins) | 2026-12-14 | 未发现 Release | 活跃 | 重点研究插件目录、清单、Skills、MCP 和分发 |
| 3 | Symphony | [openai/symphony](https://github.com/openai/symphony) | 2026-09-15 | v0.0.3（2026-09-15） | 低频维护 | 官方标注工程预览；仅在独立可信测试仓库研究 |
| 4 | Euphony | [openai/euphony](https://github.com/openai/euphony) | 2026-04-22 | 未发现 Release | 历史参考 | 先用官方在线演示或本地静态样例；需要时固定 Commit 运行 |
| 5 | Agents SDK Python | [openai/openai-agents-python](https://github.com/openai/openai-agents-python) | 2026-12-15 | v1.0.0-alpha.7（2026-12-14，预发布） | 活跃 | 重点研究；注意当前 Release 仍是 Alpha |
| 6 | ChatKit Advanced Samples | [openai/openai-chatkit-advanced-samples](https://github.com/openai/openai-chatkit-advanced-samples) | 2026-08-01 | 未发现 Release | 低频维护 | 作为场景示例研究；先核对根目录和各示例依赖、许可证 |
| 7 | OpenAI CUA Sample App | [openai/openai-cua-sample-app](https://github.com/openai/openai-cua-sample-app) | 2026-10-19 | 未发现 Release | 低频维护 | 替代旧 Testing Agent Demo；只运行内置虚构实验场景 |
| 8 | Evals | [openai/evals](https://github.com/openai/evals) | 2026-04-14 | 未发现 Release | 历史参考 | 重点学习评测数据和评分方法；同时对照当前 Dashboard Evals 能力 |
| 9 | Guardrails Python | [openai/openai-guardrails-python](https://github.com/openai/openai-guardrails-python) | 2026-12-15 | v0.3.6（2026-10-26） | 活跃 | 重点研究；按 README 核对 Preview 状态和版本要求 |
| 10 | Privacy Filter | [openai/privacy-filter](https://github.com/openai/privacy-filter) | 2026-04-22 | 未发现 Release | 历史参考 | 作为本地脱敏模型参考；固定 Commit 和模型权重版本后测试 |

## 三、从首批降级的项目

| 项目 | 最近代码提交 | 状态 | 原因 | 处理 |
|---|---|---|---|---|
| Testing Agent Demo | 2025-06-17 | 历史参考 | 长期没有代码提交 | 不作为首批运行对象；保留源码和设计思路供比较 |

替代项目是 OpenAI CUA Sample App。它包含 Playwright 浏览器操作和 PyAutoGUI 桌面操作两类示例，并提供自带的虚构实验场景。它需要 Node.js 22.20.0、pnpm 10.26.0 和 OpenAI API Key；运行会产生 API 费用。它不是完全离线的本地模型项目，也不是开箱即用的通用测试平台。

## 四、许可证核查提醒

- Codex：仓库标注 Apache-2.0。
- Plugins：仓库是插件示例集合；每个插件及其依赖仍需分别核查。
- Symphony：Apache-2.0。
- Euphony：Apache-2.0。
- Agents SDK Python：MIT。
- ChatKit Advanced Samples：GitHub API 未识别根目录 SPDX 许可证（NOASSERTION），不能据此推断可自由商用。
- CUA Sample App：仓库标注 MIT。
- Evals：GitHub API 未识别 SPDX 许可证（NOASSERTION），使用前核对 LICENSE 和数据集许可。
- Guardrails Python：MIT。
- Privacy Filter：Apache-2.0。

以上是仓库级初步核查，不代替逐项审查 LICENSE、NOTICE、模型权重、数据集、字体、图像和第三方依赖。

## 五、每次准备下载/运行前的检查清单

- [ ] 仓库仍存在，且没有被归档或禁用。
- [ ] 记录默认分支和准备运行的 Commit SHA。
- [ ] 检查最近代码提交日期和最近 Release。
- [ ] 查看 README 是否有弃用、迁移或停止维护说明。
- [ ] 核对操作系统、运行时和依赖版本。
- [ ] 核对 LICENSE、NOTICE、模型权重及数据集许可。
- [ ] 确认是否需要 API Key、模型费用和外部账号。
- [ ] 检查安全公告、已知漏洞和高风险权限。
- [ ] 确认运行数据为虚构数据，且实验环境隔离。
- [ ] 将本次核查日期和结果写入项目研究报告。

## 六、更新规则

每次开始一个新项目之前重新核查；已经运行的项目在准备升级、二次开发或投入长期使用前再次核查。不要只看 GitHub 页面显示的最近更新时间。
