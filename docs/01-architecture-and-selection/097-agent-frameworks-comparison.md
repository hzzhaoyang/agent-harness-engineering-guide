# 7 种主流 Agent 开发框架与 Harness 架构选型评测

> **模块**：01 · 架构全景与选型 ｜ **来源**：向量思维（`097`）
> **核心结论**：Framework、Runtime、Harness 不是替代关系而是向上叠加；选型关键不在功能多少，而在**默认执行机制是否贴合业务**以及**团队需要多大控制权**。

---

开发一个 Agent，最头疼的往往不是写代码，而是开源框架层出不穷：LangGraph、Claude Agent SDK、Pi、OpenClaw、DeepSeek Harness 根本不是同一类东西——有的只管流程编排，有的包圆了整套执行系统，开放的自由度天差地别。

本文从三代架构演进切入，横向拆解当下最具代表性的 7 个主流项目，给出横向对比总表，并明确选型后的三层工程落地姿势（写插件 / 调 SDK / Fork 改源码）。

![7大项目控制权光谱](./assets/097/01-7大项目控制权光谱.png)

## 01 · 三代架构演进：Framework、Runtime 与 Harness

动手选型前，先区分三个常被混用的概念：

1. **Agent Framework（2022–2023）**：封装调模型、接工具、挂知识库等通用积木，减少重复造轮子。代表：LangChain、LlamaIndex、CrewAI。适合流程简单的轻量应用（如“订单查询 Agent”）。
2. **Agent Runtime（2024）**：解决复杂业务中的状态管理、持久化、断点续跑与人工审批挂起（Human-in-the-loop）。代表：LangGraph。
3. **Agent Harness（当下主流）**：面对无法提前画死流程图的自主探索任务，围绕模型构建完整执行底座——以 **Agent Loop** 为核心，打包上下文压缩、规划、文件系统、权限拦截与子 Agent 编排。

> **架构原则**：这三代不是新淘汰旧，而是**向上叠加**。例如 LangChain（2022）→ LangGraph（2024）→ Deep Agents（2025），后者底层依然运行在前两者之上。流程简单固定用 Framework/Runtime 即可；需要自主探索复杂任务，直接站到成熟 Harness 上效率更高。

![三代架构叠加演进](./assets/097/02-三代架构叠加演进.png)

## 02 · 7 个代表项目深度横评

按主要服务场景分为四组：

* **综合任务类**：Claude Agent SDK、Deep Agents
* **编码开发类**：Pi、OpenCode（同类如 Codex CLI）
* **长期个人助手类**：OpenClaw、Hermes Agent
* **全插件平台类**：DeepSeek Harness

![四大阵营机制对照](./assets/097/03-四大阵营机制对照.png)

### 一、综合任务类：Claude Agent SDK vs. Deep Agents

#### 1. Claude Agent SDK（控制权：中低）
将 Claude Code 的成熟运行底座封装为 Python / TypeScript SDK，开箱提供 Agent Loop、工具发现、上下文管理与子 Agent 隔离。
* **定制方式**：确定性触发的 **Hooks**（工具执行前硬拦截、写完文件自动检查）、按需加载省 Token 的 **Skills**，以及自定义工具与 Subagents。
* **取舍**：可干预执行链路上的控制点，但无法整块替换底层循环或内置工具。适合认可默认范式、追求最快落地的团队。

#### 2. Deep Agents（控制权：中高）
LangChain 推出的开放式可组合 Harness，运行在 LangChain 与 LangGraph 之上：
* **Middleware 中间件**：将虚拟文件系统、长期记忆、Skills 渐进加载、上下文压缩拆为独立模块，可按需替换。
* **执行与存储解耦**：自由切换本地目录、远程沙箱或持久化存储，适合多租户企业级 Agent。
* **一句话对比**：Claude Agent SDK 开放的是执行链路上的**“控制点”**，Deep Agents 开放的是可自由拆换的**“策略模块”**。

---

### 二、编码开发类：Pi vs. OpenCode

#### 3. Pi（`pi-coding-agent`｜控制权：高）
核心标签：**极简**。默认系统提示极短，仅保留 **4 个核心工具（`read` / `write` / `edit` / `bash`）** + 支持分支回溯的 Session Tree，不强塞多余工作流。
* **扩展能力**：Extension 机制极度开放，可拦截调用、替换压缩策略甚至覆盖内置工具；自带 SDK（OpenClaw 早期即基于 Pi SDK 搭建）；源码轻量，可直接 Fork 重写 Loop。
* **适用**：工程能力强、希望从干净底座自建 Harness 的团队。

#### 4. OpenCode（控制权：中）
预置完整的软件研发多角色工作流：
* **Build Agent**：修改代码、执行命令；
* **Plan Agent**：分析出方案，默认不动源码；
* **Explore 子代理**：只读搜索代码库，防污染主上下文。
* **适用**：研发/编程类产品直接复用非常省心；若偏离研发场景，需要剥离其内置的软件工程预设。

---

### 三、长期个人助手类：OpenClaw vs. Hermes Agent

#### 5. OpenClaw（控制权：中）
核心是 **Gateway（消息网关）**，直接打通飞书、微信等日常 IM 渠道，统一处理路由、会话映射，配合定时任务与事件触发实现 7×24 小时自动巡检。适合长期在线助手，但系统较重、部署运维门槛高。

#### 6. Hermes Agent（控制权：中高）
由 Nous Research 开源，自带多渠道网关、定时任务与可插拔沙箱（Docker / SSH / 云沙箱），核心亮点是**持续自学习闭环**：通过 Memory 跨会话记录偏好，并将跑通的复杂流程自动沉淀为标准 `SKILL.md` 文件。
* **工程风险**：自学习机制是双刃剑——一旦将错误经验写入 Skill，后续会稳定复错，必须配合人工审批把关。

---

### 四、全插件平台特例：DeepSeek Harness

#### 7. DeepSeek Harness（`dsh`｜控制权：极高）
将 **“Everything is a Plugin”** 推到极致。基于元框架 Cordis，模型适配、工具表、Session 日志乃至最核心的 **`agent-loop` 主循环本身** 都是平等的可替换插件——无需 Fork 源码，通过配置打补丁即可替换主循环，甚至可将 Claude Code 与 Codex 作为子插件编排接入。
* **与 Pi 的对比**：Pi 是把核心缩到极简让你往上加；DeepSeek Harness 是把核心本身拆成可热插拔底座让你随便换。
* **代价**：仓库体量大、抽象层深、阅读与调试门槛高，普通业务 Agent 未必需要承担该复杂度。

## 03 · 7 大代表项目横评总表

![7大项目横评总表](./assets/097/04-7大项目横评总表.png)

> **核心认知**：控制权越大，绝不等于越好。多拿一份自由度，就多背一份设计、调试与长期维护成本。

## 04 · 选型后的三层落地姿势（以 Pi 为例）

1. **第一层：扩展现有产品（写 Extension / Skill）** — 团队已在用现有 CLI，只需补充公司规范检查或自动生成 PR 描述 → 别动源码，写扩展即可。
2. **第二层：开发独立 Agent 产品（调 SDK）** — 需要自有界面、账号与任务系统，但不想重写 Loop → 调成熟 SDK，外壳与业务自研，底层复用 Harness。
3. **第三层：改造底层内核（Fork 改源码 / 换 Loop 插件）** — 仅当默认循环机制从根本上卡死业务、所有扩展口均无法满足时，再动底层内核。

![Pi三层落地姿势](./assets/097/05-Pi三层落地姿势.png)

> **少走半年弯路的铁律**：开发自己的 Agent 产品，绝不等于必须从零开发自己的 Harness。

## 05 · 选型速查清单

* **流程简单明确** → 轻量 Framework（LangChain / CrewAI）
* **需要严格状态机与人工审批断点** → LangGraph
* **需要自主探索复杂任务（Harness 层）**：
  * 追求最快落地、开箱即用 → **Claude Agent SDK**
  * 开源灵活、按策略与企业沙箱定制 → **Deep Agents**
  * 极简核心起步、自主掌控全局 → **Pi**
  * 专注软件研发 / 编程工具 → **OpenCode**
  * 接飞书/微信、7×24 小时在线 → **OpenClaw**；看重自动沉淀技能与持久记忆 → **Hermes Agent**
  * 研究不同 Agent Loop 或自建全插件平台底座 → **DeepSeek Harness**
