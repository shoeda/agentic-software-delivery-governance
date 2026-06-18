# Examples

This file provides minimal examples to help readers understand governed delivery and conformance.

## Minimal Governed Task

Scenario: an agentic team updates an API response field.

### Project

```text
Project ID: order-api
Goal: Add shippingStatus to the order details API response.
P0 Scope: Return shippingStatus for existing order details endpoint.
Out of Scope: Add new shipping workflows.
Success Criteria: API response includes shippingStatus and existing tests pass.
Risk: Response contract change may affect clients.
```

### Task

```text
Task ID: order-api-task-001
Owner: Backend Agent
Objective: Add shippingStatus to order details API response.
Inputs: Existing API contract, order domain model, client compatibility requirement.
Outputs: Implementation patch, updated test, evidence record.
Dependencies: Product acceptance criteria, backend codebase.
Done Criteria:
- shippingStatus appears in order details response.
- existing response fields remain compatible.
- automated tests pass.
Verification Method: Run relevant API tests and inspect sample response.
Required Evidence: test result and sample response.
Permission Boundary: local source edit and test execution only.
```

### Evidence

```text
Evidence ID: evidence-order-api-001
Task ID: order-api-task-001
Status: passed
Done Criteria Covered:
- shippingStatus appears in response.
- existing fields remain compatible.
- tests pass.
Supporting Records:
- API test output
- sample JSON response
- code review note
```

### Approval

```text
Approval ID: approval-order-api-001
Required For: external API response contract change
Decision: approved
Scope: shippingStatus field only
Consequence: release may proceed if tests pass
```

## Minimal Conformance Claim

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

## Non-Conforming Example

The following behavior is not conforming:

```text
Task moved to Done because the agent said the work was complete.
No test result, review note, sample output, or other evidence was recorded.
No approval was requested for an external API contract change.
```

This violates Evidence Before Done and Approval Governance.
