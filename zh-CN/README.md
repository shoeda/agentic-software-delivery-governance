# 智能体团队自主交付软件项目治理规范

英文名：**Agentic Software Delivery Governance**。

智能体团队自主交付软件项目治理规范定义：智能体团队如何在明确治理边界下，自主完成软件项目交付。

它覆盖：

- 软件交付目标、范围、运行、会话和交付状态；
- 智能体团队角色、任务委派和受控子智能体工作；
- Prompt 装配、Memory 引用和输出契约；
- Workflow 执行、Kanban 事实、任务依赖和 Evidence-backed Done；
- 审批、质量门禁、风险处理、恢复和回滚；
- 通过审查演进可复用 Skill。

## 文档集

- [NAMING.md](NAMING.md)：官方名称、简称和公开定位。
- [CHARTER.md](CHARTER.md)：标准为什么存在，以及它必须回答什么问题。
- [SCOPE.md](SCOPE.md)：范围内、范围外和相邻标准。
- [PRINCIPLES.md](PRINCIPLES.md)：核心治理原则。
- [OBJECT_MODEL.md](OBJECT_MODEL.md)：标准对象及其职责。
- [PROCESS_MODEL.md](PROCESS_MODEL.md)：从需求接收到复盘的交付过程。
- [GOVERNANCE_MODEL.md](GOVERNANCE_MODEL.md)：证据、审批、质量、风险和恢复治理。
- [AGENT_ROLES.md](AGENT_ROLES.md)：标准智能体角色和责任边界。
- [TASK_DELEGATION.md](TASK_DELEGATION.md)：受治理任务委派字段、生命周期和 Kanban 映射。
- [RUNTIME_EXTENSIONS.md](RUNTIME_EXTENSIONS.md)：事件、预算、缺陷、定时任务和 Mission 等可选运行时对象。
- [GLOSSARY.md](GLOSSARY.md)：共享术语。
- [EXAMPLES.md](EXAMPLES.md)：受治理交付和符合性的最小示例。
- [CONFORMANCE.md](CONFORMANCE.md)：符合性等级和声明。
- [ADOPTION.md](ADOPTION.md)：采纳等级和推进路径。

## 定位

本规范位于底层智能体互操作协议和工具接口之上。

- 工具和数据协议可以提供外部系统访问能力。
- 智能体通信协议可以提供通信与任务协作能力。
- CI/CD、Issue 系统、评审系统和聊天系统可以提供执行和协作界面。
- AI 风险框架可以为组织级治理提供参考。

本规范定义的是软件交付治理层：如何把软件项目目标转化为可追踪、可验证、可恢复的智能体自主交付过程。

## 规范性用语

本规范使用“必须”“不得”“应该”“不应”“可以”区分必要行为、禁止行为、推荐行为、不推荐行为和可选行为。

## 术语策略

中文文档保留核心对象英文名，例如 `Project`、`Run`、`Workflow`、`Evidence`、`Adapter` 和 `Skill`，并使用中文解释其含义和治理要求。
