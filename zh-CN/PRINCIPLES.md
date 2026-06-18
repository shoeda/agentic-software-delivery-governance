# 治理原则

## 1. Evidence 先于 Done

除非 Evidence 覆盖 Done Criteria，否则任务不应进入 Done。

## 2. 状态必须可检查

Project、Run、Session、Task、Workflow、Kanban、Prompt、Memory、Evidence、Approval、Risk 和 Adapter 状态必须能被人和机器检查。

## 3. 权限必须明确

智能体团队必须知道哪些动作可以自主执行，哪些动作需要审批，哪些动作被禁止。

## 4. Prompt 是执行产物

Prompt 是版本化的指令包，由项目状态、Profile、Memory、Workflow、Task 上下文、Policy、Skill 和输出契约装配而成。

## 5. Memory 必须受治理

Memory 是可信上下文，不是无边界的聊天记录堆积。它必须分层、有来源、有范围，并被有意更新。

## 6. 委派必须有边界

专业智能体和子智能体必须接收有范围的任务、最小必要 Memory、明确权限、Done Criteria 和所需 Evidence。

## 7. 风险会阻断不安全推进

高风险工作必须触发缓解、审批、回滚、恢复或更安全的方案，之后才能继续推进交付。

## 8. 自主必须伴随恢复能力

如果没有保留足够的上下文、Artifact 和回滚元数据来从失败中恢复，自主交付就不算受治理。

## 9. Skill 通过审查演进

可复用 Skill 可以持续改进，但 Skill 变更必须可提议、可评估、可版本化、可回滚。
