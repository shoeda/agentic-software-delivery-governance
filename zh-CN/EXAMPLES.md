# 示例

本文提供最小示例，帮助读者理解受治理交付和符合性声明。

## 最小受治理任务

场景：智能体团队更新一个 API 响应字段。

### Project

```text
Project ID: order-api
Goal: 在订单详情 API 响应中增加 shippingStatus。
P0 Scope: 现有订单详情接口返回 shippingStatus。
Out of Scope: 新增物流 Workflow。
Success Criteria: API 响应包含 shippingStatus，且现有测试通过。
Risk: 响应契约变化可能影响客户端。
```

### Task

```text
Task ID: order-api-task-001
Owner: Backend Agent
Objective: 在订单详情 API 响应中增加 shippingStatus。
Inputs: 现有 API 契约、订单领域模型、客户端兼容性要求。
Outputs: 实现补丁、更新后的测试、Evidence 记录。
Dependencies: 产品验收标准、后端代码库。
Done Criteria:
- shippingStatus 出现在订单详情响应中。
- 现有响应字段保持兼容。
- 自动化测试通过。
Verification Method: 运行相关 API 测试并检查样例响应。
Required Evidence: 测试结果和样例响应。
Permission Boundary: 仅允许本地源码编辑和测试执行。
```

### Evidence

```text
Evidence ID: evidence-order-api-001
Task ID: order-api-task-001
Status: passed
Done Criteria Covered:
- shippingStatus 出现在响应中。
- 现有字段保持兼容。
- 测试通过。
Supporting Records:
- API 测试输出
- 样例 JSON 响应
- 代码评审记录
```

### Approval

```text
Approval ID: approval-order-api-001
Required For: 外部 API 响应契约变化
Decision: approved
Scope: 仅限 shippingStatus 字段
Consequence: 测试通过后可以发布
```

## 最小符合性声明

```text
Supported Conformance Level: Level 3 Evidence Conformance
Supported Objects: Project, Run, Session, Task, Kanban Card, Prompt, Memory, Evidence, Approval, Risk, Adapter
Supported Gates: Done Criteria check, evidence coverage check, approval gate
Evidence Model: stable evidence ID, task reference, Done Criteria coverage, supporting records
Permission Model: read, internal write, restricted action approval
Supported Runtime Extensions: Event, Defect
System Boundary: local repository workflow and CI test evidence
Known Limitations: no production deployment automation
```

## 不符合示例

以下行为不符合本规范：

```text
因为智能体声称工作已完成，所以 Task 被移动到 Done。
没有记录测试结果、评审记录、样例输出或其他 Evidence。
外部 API 契约变化没有请求 Approval。
```

这违反 Evidence Before Done 和 Approval Governance。
