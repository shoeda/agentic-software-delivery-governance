# 术语表

本术语表定义智能体团队自主交付软件项目治理规范中的共享术语。

## 核心术语

| 术语 | 含义 |
|---|---|
| Project | 软件交付的顶层容器，包含目标、范围、约束、成功标准、状态、风险、审批和 Artifact。 |
| Run | 交付 Pipeline 的一次具体执行实例。 |
| Session | 有边界的编排窗口，用于加载上下文、执行工作、持久化状态并报告状态。 |
| Profile | 运行模式，定义优先级、权限、风险容忍度、Workflow、Skill 和输出偏好。 |
| Agentic Team | 参与受治理软件交付的智能体集合。 |
| Agent Role | 智能体团队内部的责任类型。 |
| Agent | 在一个或多个 Role 和 Profile 下行动的具体执行参与者。 |
| Task | 最小的受治理、可执行、可验证、可追踪交付工作单元。 |
| Workflow | 可执行的受治理流程，包含触发器、步骤、权限、输出、失败策略和审计日志。 |
| Pipeline | 由阶段和 Checkpoint 组成的可复用交付流程。 |
| Kanban Card | 可见的任务状态事实记录。 |
| Prompt | 版本化执行产物，由身份、Profile、Memory、Workflow、Task、Policy、Skill、工具边界和输出契约装配而成。 |
| Memory | 受治理的可信上下文，区分身份、项目、运行、智能体、会话和学习层。 |
| Evidence | 将输出和检查映射到 Done Criteria 的证明对象。 |
| Approval | 针对超出自主权限动作的受治理决策门禁。 |
| Risk | 可能影响交付安全、质量、范围、成本、进度或信任的受跟踪条件。 |
| Policy | 自动化与权限规则。 |
| Checkpoint | 阶段门禁，在推进前评估准备度、质量、Evidence、审批和风险。 |
| Artifact | 交付输出或支持性记录。 |
| Adapter | 治理层和任务执行引擎之间的边界。 |
| Skill | 通过审查、评估、版本化和回滚演进的可复用交付能力。 |

## 运行时扩展术语

| 术语 | 含义 |
|---|---|
| Event | 可能需要解释和动作响应的运行时状态变化。 |
| Schedule | 受治理 Workflow 的周期性触发器。 |
| Mission | Run 内部的阶段级目标。 |
| Defect | 交付或运行过程中发现并确认的质量问题。 |
| Budget | Run、Workflow、Task、Agent、Sub-Agent、Retry、Exploration、Context、Schedule 或 Adapter 的执行限制。 |
| Decision | 影响范围、架构、质量、风险、发布或治理的重要选择。 |
| Change Proposal | 对规范、实现、Policy、Schema、Skill 或治理模型的重要变更提议。 |

## Done

Done 是已验证的交付状态。执行停止或 Kanban card 移动并不等于 Done。Done 需要输出匹配、Done Criteria 满足，并有 Evidence 支撑。

## Evidence-backed Delivery

Evidence-backed Delivery 指交付推进基于可审查证明，而不是仅基于智能体声明。
