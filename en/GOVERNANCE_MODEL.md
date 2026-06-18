# Governance Model

## Governance Loop

A governed agentic team repeatedly executes:

1. Observe project, run, task, memory, artifact, Kanban, approval, and risk state.
2. Interpret events, blockers, and dependency changes.
3. Decide the next safe action using policy.
4. Assemble prompt and output contract.
5. Dispatch governed work.
6. Verify outputs against Done Criteria, quality gates, evidence, approvals, and risks.
7. Persist Kanban, Memory, Evidence, Artifact, Approval, Risk, and Session updates.
8. Escalate decisions, defects, risks, scope changes, and approval needs.
9. Report current status and next steps.

## Action Governance

Actions should be classified as:

- read;
- internal write;
- external;
- destructive;
- financial;
- production;
- scheduled.

External, destructive, financial, and production actions require approval unless a specific pre-approved policy exists.

## Evidence Governance

Evidence must:

- have a stable identifier;
- reference the project and task;
- cover each relevant Done Criterion;
- include status and timestamp;
- preserve supporting observations, checks, artifacts, logs, tests, screenshots, review notes, release records, or rollback records.

## Approval Governance

Approval is required for:

- production release or rollback;
- irreversible deletion or overwrite;
- external commitments;
- financial actions;
- security-sensitive actions;
- scope changes that affect cost, schedule, trust, or risk;
- release with unresolved high risks;
- sub-agents or workflows with restricted permissions.

## Quality Gates

Quality gates should exist before:

- moving from discovery to build;
- marking implementation complete;
- marking verification complete;
- releasing to production;
- archiving a project as completed.

## Risk Governance

Risks should include:

- severity;
- impact;
- owner;
- trigger;
- treatment plan;
- escalation path;
- status.

High-risk items should block release until resolved, accepted, mitigated, or explicitly approved.

## Memory Governance

Memory must separate:

- identity principles;
- confirmed project facts;
- current run state;
- agent-specific perspective;
- session context;
- validated learning.

Assumptions must be marked with a verification method. Stable conclusions from agents or sub-agents require review before becoming project memory.

## Delegation Governance

Sub-agent work requires:

- origin agent;
- supervising orchestrator;
- scoped task;
- minimal memory access;
- minimal tool permissions;
- Done Criteria;
- required evidence;
- budget or deadline;
- retirement condition.

Sub-agent results cannot merge into parent work without evidence and review.

## Recovery Governance

Every governed workflow that performs source, infrastructure, production, external, or restricted changes should preserve:

- applied artifact references;
- test or verification evidence;
- rollback strategy;
- owner;
- recovery status.

Recovery may pause, rollback, replan, escalate, split scope, or restart a run.
