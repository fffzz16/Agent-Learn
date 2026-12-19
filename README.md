# Agent-Learn

**Agent 原理、架构与工程实践**

## 项目简介

Agent-Learn 是一个围绕 AI Agent 技术体系建立的长期学习与工程实践项目，旨在系统性地学习、理解和掌握 Agent 的核心原理、系统架构及工程化实现方法。

本项目以理论学习与工程实践相结合为主线，从 Agent 基础概念出发，逐步深入模型接入、Agent 核心控制、工具系统、MCP 协议、上下文与记忆管理、数据持久化、任务调度、执行可靠性、安全治理、可观测性以及工程化与评测体系等核心领域。

在理论学习之外，项目将结合实际工程项目 **Agent Harness Lab**，通过架构设计、技术选型、代码实现、数据库设计、测试验证和问题复盘，将理论知识转化为可运行、可验证的工程实践经验。

## 项目目标

1. **建立完整的知识体系**：形成从 Agent 基础原理到复杂系统架构的系统性认知。
2. **掌握核心工程技术**：深入理解 MCP、Runtime、Lifecycle、Memory、Recovery、Permission、Observability 等关键技术。
3. **提升架构设计能力**：掌握 Agent 系统的模块划分、职责边界、数据流、控制流及系统演化方法。
4. **积累工程实践经验**：通过真实项目开发，验证技术方案，沉淀可复用的工程方法与开发规范。
5. **形成持续学习机制**：不断更新技术知识、完善实践文档，逐步建立个人 Agent Harness 工程能力。

## 内容组织原则

- 理论与实践相结合：既解释技术原理，也记录实际工程实现。
- 通用知识与项目实现分离：通用技术知识独立整理，具体项目实现单独归档。
- 注重可验证性：尽可能通过代码、测试用例和实际运行结果验证技术理解。
- 持续迭代：根据技术发展和项目实践不断修订、补充和完善文档。

本仓库将作为长期维护的个人技术知识库，记录从 Agent 基础认知到 Agent Harness 工程实践的完整学习与成长过程。

## 目录结构

```
Agent学习与工程实践/
│
├── README.md
│
├── 第一章-认识Agent/
│   ├── 1.1 什么是Agent.md
│   ├── 1.2 Agent的发展背景.md
│   ├── 1.3 Agent能够做什么.md
│   ├── 1.4 Agent与传统软件的区别.md
│   ├── 1.5 Agent的典型应用场景.md
│   └── 1.6 Agent工程化为什么重要.md
│
├── 第二章-Agent核心概念/
│   ├── 2.1 人工智能与大语言模型.md
│   ├── 2.2 Prompt与指令.md
│   ├── 2.3 Context上下文.md
│   ├── 2.4 Tool Calling工具调用.md
│   ├── 2.5 Memory记忆.md
│   ├── 2.6 Planning任务规划.md
│   ├── 2.7 Agent Loop执行循环.md
│   ├── 2.8 MCP协议.md
│   ├── 2.9 Workflow工作流.md
│   ├── 2.10 Multi-Agent多智能体.md
│   └── 2.11 Agent Harness.md
│
├── 第三章-Agent总体架构/
│   ├── 3.1 最小Agent架构.md
│   ├── 3.2 Agent基本工作流程.md
│   ├── 3.3 Agent总体架构组成.md
│   ├── 3.4 Agent各模块之间的关系.md
│   ├── 3.5 Agent的数据流与控制流.md
│   ├── 3.6 Agent架构的逐步演化.md
│   └── 3.7 Agent Harness总体架构.md
│
├── 第四章-模型接入与交互/
│   ├── 4.1 大语言模型在Agent中的作用.md
│   ├── 4.2 模型服务与API接入.md
│   ├── 4.3 Model Adapter模型适配器.md
│   ├── 4.4 模型交互管理.md
│   └── 4.5 模型调用成本与资源管理.md
│
├── 第五章-Agent核心控制/
│   ├── 5.1 Agent核心组成.md
│   ├── 5.2 Agent Loop执行循环.md
│   ├── 5.3 Agent任务规划Planning.md
│   ├── 5.4 Agent行动与决策.md
│   ├── 5.5 Agent执行模式.md
│   ├── 5.6 Agent状态管理.md
│   └── 5.7 Agent协作与多Agent控制.md
│
├── 第六章-工具系统与MCP协议/
│   ├── 6.1 Tool工具系统.md
│   ├── 6.2 Tool Calling工具调用机制.md
│   ├── 6.3 MCP协议基础.md
│   ├── 6.4 MCP Host、Client与Server.md
│   ├── 6.5 MCP核心能力.md
│   ├── 6.6 MCP通信机制.md
│   ├── 6.7 MCP Transport传输层.md
│   └── 6.8 MCP安全与工程管理.md
│
├── 第七章-上下文、记忆与数据持久化/
│   ├── 7.1 Context上下文管理.md
│   ├── 7.2 Memory记忆系统.md
│   ├── 7.3 TaskMemory、ResultStore与CheckpointStore.md
│   ├── 7.4 数据建模与数据契约.md
│   ├── 7.5 Repository Pattern.md
│   ├── 7.6 PostgreSQL数据库.md
│   ├── 7.7 数据库连接与Migration迁移.md
│   └── 7.8 Transaction事务与并发控制.md
│
├── 第八章-任务运行、调度与可靠性/
│   ├── 8.1 Runtime基本概念与职责边界.md
│   ├── 8.2 Task任务模型与Manifest.md
│   ├── 8.3 Task Lifecycle任务生命周期.md
│   ├── 8.4 RuntimeExecutor执行器.md
│   ├── 8.5 Scheduler任务调度.md
│   ├── 8.6 Lease、Heartbeat与Fencing Token.md
│   ├── 8.7 执行超时与任务取消.md
│   ├── 8.8 多Runtime协作与故障接管.md
│   ├── 8.9 Recovery基本原理与故障类型.md
│   ├── 8.10 Recovery Plan与RecoveryCoordinator.md
│   ├── 8.11 Runtime Recovery恢复机制.md
│   ├── 8.12 任务一致性与幂等性.md
│   └── 8.13 Retry重试与可靠性策略.md
│
├── 第九章-安全治理与可观测性/
│   ├── 9.1 Agent安全基础与权限模型.md
│   ├── 9.2 Permission权限校验与授权机制.md
│   ├── 9.3 Tool权限控制.md
│   ├── 9.4 Agent安全防护与权限架构.md
│   ├── 9.5 Observability可观测性基础.md
│   ├── 9.6 Logging日志系统.md
│   ├── 9.7 Tracing执行追踪.md
│   ├── 9.8 Metrics性能指标.md
│   ├── 9.9 错误与异常管理.md
│   └── 9.10 Agent执行过程可视化.md
│
├── 第十章-Agent工程化与评测/
│   ├── 10.1 Agent工程化基础.md
│   ├── 10.2 Skills技能系统.md
│   ├── 10.3 Agent执行策略.md
│   ├── 10.4 Agent测试体系.md
│   ├── 10.5 Agent评测体系.md
│   ├── 10.6 Agent质量管理.md
│   └── 10.7 Agent部署与版本管理.md
│
├── 第十一章-Agent Harness Lab工程实践/
│   ├── 11.1 项目背景、目标与建设范围.md
│   ├── 11.2 项目技术选型与开发环境.md
│   ├── 11.3 项目目录结构与工程组织.md
│   ├── 11.4 项目总体架构.md
│   ├── 11.5 核心模块职责、依赖与架构映射.md
│   ├── 11.6 Stage 0：基础工程建设.md
│   ├── 11.7 Stage 1：MCP基础与实战.md
│   ├── 11.8 Stage 2：数据持久化与Repository.md
│   ├── 11.9 Stage 3：Runtime与Lifecycle.md
│   ├── 11.10 Stage 4：Memory与Recovery.md
│   ├── 11.11 Stage 5：Permission权限模型.md
│   ├── 11.12 Stage 6：Observability可观测性.md
│   ├── 11.13 Stage 7：模型接入、Skills与Agent评测.md
│   ├── 11.14 数据模型、数据库设计与迁移.md
│   ├── 11.15 核心执行流程与关键代码分析.md
│   ├── 11.16 测试体系、验收标准与结果.md
│   ├── 11.17 开发时间线、关键决策与Git版本管理.md
│   ├── 11.18 开发问题、解决方案与遗留事项.md
│   └── 11.19 项目总结、能力复用与后续演进规划.md
│
└── 第十二章-总结与展望/
    ├── 12.1 Agent知识体系总结.md
    ├── 12.2 Agent架构总结.md
    ├── 12.3 Agent Harness工程总结.md
    ├── 12.4 项目实践经验总结.md
    ├── 12.5 后续学习方向.md
    ├── 12.6 专业术语表.md
    ├── 12.7 技术参考资料.md
    └── 12.8 常用工具与开发命令.md
```
