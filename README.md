# Agent Harness Engineering Guide（向量思维）

**[向量思维 · 视频配套资料全集](https://github.com/hzzhaoyang/vector-thinking)**　按期号和标题查找口播原文、工程资料与高清配图

> **拆透 Agent 底层 Harness 工程设计，帮你把 Agent 从“能跑的 Demo”做成“能交付的系统”。**

本仓库由 **「向量思维」** 持续维护，系统整理我们在 AI Agent 架构选型、Harness 核心机制、主流开源项目源码拆解、生产级交付与评测方面的工程实践笔记与配套代码。

---

## 仓库目录与阅读路线

### 01 · 架构全景与选型（`docs/01-architecture-and-selection/`）
先建立全局视角：分清 Framework / Runtime / Harness，理清一条请求在 Agent 内部的完整链路。
- [x] [7 种主流 Agent 开发框架与 Harness 架构选型评测（含控制权光谱与横评总表）](./docs/01-architecture-and-selection/097-agent-frameworks-comparison.md)
- [x] [AI Agent 的 20 步全流程：Skill 与 MCP 到底在哪一步接入？](./docs/01-architecture-and-selection/085-agent-20-step-workflow.md)
- [x] [从哲学到决策智能 Agent · 4 层 9 学科全景图](./docs/01-architecture-and-selection/assets/102/decision-intelligence.png)

### 02 · Harness 核心原理（`docs/02-harness-core-principles/`）
深入语言模型之外的运行底座：循环、工具、记忆、压缩、权限与扩展。
- [x] [Agent Harness 的七个子系统与 100 行最小实现](./docs/02-harness-core-principles/070-harness-7-subsystems-and-minimal-impl.md)
- [x] [12 种 Agent Harness 核心设计模式速查指南](./docs/02-harness-core-principles/077-12-agent-harness-patterns.md)
- [ ] 从 SWE-Agent 到 MCP：Harness 底层设计原理（整理入库中）
- [ ] Agent 循环设计的 5 个关键问题（整理入库中）
- [ ] Agent Harness 实战：纠偏与熔断机制（整理入库中）
- [x] [Agent 记忆系统的 12 步闭环：会话隔离与上下文降级](./docs/02-harness-core-principles/101-agent-memory.md)

### 03 · 源码级案例拆解（`docs/03-source-code-teardowns/`）
- [ ] 拆解 11 个主流 Agent 的 Harness 设计差异（整理入库中）
- [ ] 烧 200 万 Token，拆开 Pi Agent 底层实现（整理入库中）
- [ ] Raven 多 Harness 协作架构拆解（整理入库中）

### 04 · 从能跑到能交付：评测与生产实践（`docs/04-production-and-eval/`）
- [x] [Agent 从“能跑”到“能交付”：生产级开发与验收全路线](./docs/04-production-and-eval/096-from-demo-to-production.md)
- [ ] Agent 评测从零到一：如何应对非确定性输出（整理入库中）
- [ ] 斯坦福 CS329Z：从能演示到真正能交付（整理入库中）
- [ ] Agent 产品如何做并发性能测试（整理入库中）

### 05 · 「手搓 Agent」实战课代码（`docs/05-build-your-own-agent/`）
- [ ] **[连载预告] 从零手搓一个可交付的 Agent Harness（代码 + 架构文档）** — [查看预告说明](./docs/05-build-your-own-agent/README.md)

---

## 交流与共创

如果你正在开发或落地生产级 Agent，欢迎通过以下方式和我们直接交流：
* **提 Issue 讨论**：在开发 Agent 时卡在检索、工具设计、上下文压缩、评测或架构选型的具体问题，欢迎直接提 Issue，我们会挑选典型问题在后续内容与开源笔记中深入拆解。
* **加入交流群**：在 **小红书 / 抖音** 搜索 **「向量思维」**，主页可直接加入我们的粉丝交流群。
* **更多平台**：微信公众号搜索 **「向量思维」**。

> 如果这份工程指南对你有帮助，欢迎点一个 **Star** ⭐ 方便随时查阅与接收后续「手搓 Agent」代码更新。

## 视频口播原文

- [第 070 期 · Harness 的七个部分与最小实现](./transcripts/070.md)
- [第 077 期 · 12 种 Agent Harness 设计模式](./transcripts/077.md)
- [第 085 期 · AI Agent 的 20 步全流程](./transcripts/085.md)
- [第 096 期 · Agent 从能跑到能交付](./transcripts/096.md)
- [第 097 期 · 7 种 Agent 开发框架评测](./transcripts/097.md)
- [第 101 期 · Agent 记忆系统全流程](./transcripts/101.md)
- [第 102 期 · 从哲学到决策智能 Agent](./transcripts/102.md) · [高清全景图](./docs/01-architecture-and-selection/assets/102/decision-intelligence.png)
