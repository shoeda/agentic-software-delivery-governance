# 对象模型

本文定义智能体团队自主交付软件项目治理规范的核心对象。

本文对象为核心规范对象。可选运行时对象见 [RUNTIME_EXTENSIONS.md](RUNTIME_EXTENSIONS.md)。

## Project

软件交付的顶层容器。

职责：

- 定义目标、背景、范围、约束、成功标准和当前状态；
- 拥有活跃 Run、Session、Workflow、Kanban 状态、Memory 引用、Artifact 索引、审批和风险。

## Run

交付 Pipeline 的一次具体执行实例。

职责：

- 跟踪阶段、执行状态、任务、依赖、阻塞、审批、风险、Artifact 和 Checkpoint；
- 记录一个交付周期中的变化。

## Session

一次有边界的编排窗口。

职责：

- 加载上下文、选择 Profile、构建或恢复 Prompt、执行编排循环、持久化状态并报告状态。

## Profile

编排智能体或专业智能体的运行模式。

职责：

- 定义优先级、风险容忍度、默认 Workflow、Skill、输出偏好和权限敏感度。
- 可根据实现应用于编排智能体、专业智能体、Workflow 或 Session。

## Agentic Team

参与交付的专业智能体集合。

职责：

- 执行角色特定工作；
- 返回受治理的输出、Evidence、风险、Memory 写入提议和 Artifact 引用。

## Agent Role

智能体团队中的责任类型。

职责：

- 定义所有权边界、非职责、质量期望、协作规则和升级条件。

## Agent

在一个或多个 Role 和 Profile 下行动的具体执行参与者。

职责：

- 接收受治理任务；
- 在被分配的 Role、Profile、Memory、权限和 Evidence 边界内运行。

## Task

软件交付中最小的受治理工作单元。

职责：

- 定义目标、负责人、输入、输出、依赖、Done Criteria、验证方式、权限和所需 Evidence；
- 只有在标准和证据允许时，才能流转 Kanban 状态。

## Workflow

可执行的受治理流程。

职责：

- 定义触发器、输入、步骤、动作、输出、负责人、权限、超时、失败策略和审计日志；
- 更新 Run Memory、Kanban、Evidence 和报告。

## Pipeline

由阶段和 Checkpoint 组成的可复用交付流程。

职责：

- 定义阶段、智能体、Workflow、Artifact、Checkpoint、失败恢复和 Done Criteria。

## Kanban Card

可见的任务状态事实记录。

职责：

- 跟踪负责人、泳道、优先级、列、阻塞、依赖、Evidence 和状态流转。

## Prompt

版本化的执行产物。

职责：

- 装配身份、Profile、Memory、Workflow、Task、Policy、Skill、工具边界和输出契约上下文；
- 定义智能体或 Adapter 必须产出什么。

## Memory

可信上下文和学习状态。

职责：

- 区分身份、项目、运行、智能体、会话和学习上下文；
- 保留来源、范围、状态、新鲜度和更新历史。

## Evidence

Done 的证明对象。

职责：

- 将输出和检查映射到 Done Criteria；
- 保留观察、测试、日志、截图、评审记录、发布记录、回滚记录或其他支持性 Artifact。

## Approval

受治理的决策门禁。

职责：

- 阻断超出自主权限的动作；
- 记录决策、审批人、范围、原因、时间和后果。

## Risk

可能影响交付安全、质量、范围、成本、进度或信任的受跟踪条件。

职责：

- 记录严重性、影响、负责人、触发条件、处理方案、升级路径和状态。

## Policy

自动化与权限规则。

职责：

- 定义允许动作、受限动作、审批要求、质量门禁、风险规则和恢复规则。

## Checkpoint

Pipeline 或 Workflow 中的阶段门禁。

职责：

- 在允许推进前评估准备度、质量、Evidence、审批和风险。

## Artifact

交付输出或支持性记录。

职责：

- 记录被生成、修改、审查、测试、发布或归档的材料。

## Adapter

治理层和任务执行引擎之间的边界。

职责：

- 接收受治理的任务上下文；
- 返回受治理的任务结果、Evidence、输出、Memory 写入提议、风险或阻塞信息，以及恢复元数据；
- 不得越过声明的权限边界。

## Skill

可通过审查演进的可复用交付能力。

职责：

- 记录适用场景、输入、输出、步骤、验收标准、版本、评估和回滚路径。
