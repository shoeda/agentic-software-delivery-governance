# 任务委派

任务委派定义如何将受治理工作分配给专业智能体、子智能体、Workflow 或 Adapter。

## 委派原则

被委派任务必须可执行、可验证、可追踪。

如果任务缺少以下内容，不应进行委派：

- 明确目标；
- 足够输入或明确假设；
- 可验证输出；
- Done Criteria；
- 依赖说明；
- 权限边界；
- 失败策略。

## 委派字段

每个被委派任务应该定义：

- task ID；
- 目标智能体、Workflow、子智能体或 Adapter；
- Mission 或阶段目标；
- 上下文；
- 目标；
- 输入；
- 预期输出；
- 依赖；
- 约束；
- 权限；
- Memory 引用；
- Done Criteria；
- 验证方式；
- Evidence 要求；
- 失败策略；
- 截止时间或预算；
- Kanban card。

## 生命周期

被委派任务可以流转经过：

- Drafted；
- Delegated；
- Accepted；
- InProgress；
- Submitted；
- Verifying；
- Rework；
- Done；
- Blocked；
- Cancelled。

## Kanban 映射

每个被委派任务应该映射到一个 Kanban card。

推荐状态映射：

- Drafted -> Backlog；
- Delegated 或 Accepted -> Ready；
- InProgress -> InProgress；
- Submitted -> Review；
- Verifying -> Verify；
- Rework -> InProgress；
- Done -> Done；
- Blocked -> Blocked；
- Cancelled -> Archived。

Done 需要 Evidence。

## Rework

当输出存在以下情况时，需要 Rework：

- 违反 Done Criteria；
- 缺少 Evidence；
- 违反约束；
- 未经审批影响 P0 范围；
- 引入高风险；
- 与 Project Memory 冲突。

超过重试预算的重复 Rework 应触发升级或重计划。

## 子智能体委派

专业智能体可以请求子智能体帮助，但最终创建权限保留给编排智能体。

子智能体请求应该包含：

- 来源智能体；
- 请求的子智能体类型；
- 原因；
- 范围；
- 输入；
- 预期输出；
- Done Criteria；
- 验证方式；
- Memory 读取范围；
- Memory 写入范围；
- 工具权限；
- 预算；
- 截止时间；
- 递归权限；
- 退役条件；
- 风险。

没有 Evidence 和审查，子智能体输出不能合并到父任务。
