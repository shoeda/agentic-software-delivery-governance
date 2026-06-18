# 运行时扩展

运行时扩展定义实现可以按需增加的可选对象，用于更深入的执行控制。

这些扩展不是基础符合性的必要条件，但有助于生产级系统保留可追踪性、安全性和恢复能力。

## Event

Event 是可能需要动作响应的运行时状态变化。

常见 Event 类型：

- TaskCompleted；
- TaskFailed；
- DependencyBlocked；
- RiskRaised；
- ScopeChanged；
- ApprovalRequired；
- ApprovalGranted；
- ApprovalRejected；
- DefectFound；
- KanbanChanged；
- WorkflowFailed；
- ScheduleTriggered；
- ProfileChanged；
- PromptGenerated；
- SubAgentRequested；
- SubAgentCompleted；
- SessionClosed；
- ReleaseCompleted。

Event 应触发解释和动作，而不只是被记录。

## Schedule

Schedule 是受治理 Workflow 的周期性触发器。

Schedule 字段应该包含：

- schedule ID；
- recurrence rule；
- target workflow；
- project 或 profile scope；
- 输入；
- 权限等级；
- 失败策略；
- last run；
- next run；
- owner。

Schedule 默认可以执行只读和内部写入动作。外部、破坏性、财务或生产动作需要审批，除非存在预批准 Policy。

## Mission

Mission 是 Run 内部的阶段级目标。

Mission 字段应该包含：

- mission ID；
- 阶段；
- 目标；
- owner；
- 相关任务；
- 依赖；
- Done Criteria；
- Checkpoint；
- 风险；
- 状态。

Mission 用于组织任务，但不能替代任务级 Evidence。

## Defect

Defect 是交付或运行过程中发现并确认的质量问题。

推荐 Defect 等级：

- Blocker；
- Critical；
- Major；
- Minor；
- Trivial。

Blocker 必须在发布前修复。Critical 需要修复，或通过明确审批后携带。Major 需要影响评估。Minor 和 Trivial 可以带负责人跟踪，或记录关闭原因。

## Budget

Budget 是 Run、Workflow、Task、Agent、Sub-Agent、Retry、Exploration、Context、Schedule 或 Adapter 的执行限制。

Budget 字段应该包含：

- budget type；
- limit；
- consumed amount；
- owner；
- threshold；
- over-budget action；
- approval rule。

超预算执行应该停止探索、保护 P0 范围、复用已有 Skill 或 Artifact、暂停自动化，或请求审批。

## Decision

Decision 记录影响范围、架构、质量、风险、发布或治理的重要选择。

Decision 字段应该包含：

- decision ID；
- context；
- options；
- selected option；
- rationale；
- approver 或 owner；
- affected objects；
- timestamp；
- reversal 或 review condition。

重要 Decision 应可追踪到 Project Memory 和相关 Artifact。

## Change Proposal

Change Proposal 记录对规范、实现、Policy、Schema、Skill 或治理模型的重要变更提议。

Change Proposal 字段应该包含：

- summary；
- motivation；
- proposal；
- affected concepts；
- compatibility；
- security considerations；
- examples；
- schema changes；
- alternatives。

Change Proposal 用于让治理演进可审查、可回滚。
