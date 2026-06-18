# 符合性

符合性描述系统、Workflow 或团队如何声明其符合智能体团队自主交付软件项目治理规范。

## 符合性等级

### Level 1：对象符合

符合性系统可以表达核心对象：

- Project
- Run
- Session
- Profile
- Agentic Team
- Agent Role
- Agent
- Task
- Workflow
- Pipeline
- Kanban Card
- Prompt
- Memory
- Evidence
- Approval
- Risk
- Policy
- Checkpoint
- Artifact
- Adapter
- Skill

### Level 2：工作流符合

符合性工作流可以：

- 构建任务依赖顺序；
- 分派有边界的任务；
- 推进 Kanban 状态；
- 持久化 Run Memory；
- 输出可审查的交付报告。

Level 2 可以推进 Workflow 状态，但当声明工作进入 Done 时，仍需要 Evidence。

### Level 3：证据符合

符合性系统执行：

- Done Criteria；
- Evidence 覆盖；
- 可审查 Artifact；
- 验证状态；
- 输出契约。

### Level 4：治理符合

符合性系统执行：

- 审批门禁；
- 风险升级；
- 权限边界；
- 质量门禁；
- 回滚元数据；
- 恢复行为。

### Level 5：学习符合

符合性系统支持：

- Skill gap；
- Skill proposal；
- Skill evaluation；
- 版本化 Skill adoption；
- Skill rollback。

## 必要声明

符合性声明应说明：

- 支持的符合性等级；
- 支持的对象；
- 支持的门禁；
- Evidence model；
- 权限模型；
- 支持的运行时扩展；
- 系统边界；
- 已知限制。

## 不符合声明

如果系统存在以下情况，不应声明符合本规范：

- 没有 Evidence 就标记任务 Done；
- 无法检查任务状态；
- 允许未经审批的受限动作；
- 没有审批边界；
- 对自主变更没有恢复路径。
