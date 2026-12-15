# OpenAI-Lab 工作指南

## 先读

- README.md：实验室简介。
- docs/research-roadmap.md：研究目标和四条主线。
- docs/first-batch-projects.md：首批研究范围。
- docs/maintenance-status.md：维护状态及运行前检查。
- docs/research-method.md：研究流程。
- docs/safety-and-license.md：安全和许可证。
- tasks/active/：当前执行任务。
- templates/：报告与实验记录模板。

## 工作规则

一次只处理当前研究任务。先核对上游维护状态、版本、许可证和本地环境，再实施。实际运行和验证优先于长篇介绍，记录失败和限制，不虚构结果。没有用户体验反馈，不标记人工验收通过。

本仓库公开。第三方源码、模型、依赖、密钥、公司/客户数据、个人本机绝对路径、未脱敏会话和日志不得提交。上游源码及独立实验应用放在仓库外。除非用户另行明确授权，不修改其他仓库，不调用额外付费 API，不升级现有工具，不发布实验服务到公网。

完成后按任务验收项自查，检查 Git 差异和敏感信息，再提交经过核实的公开研究记录。
