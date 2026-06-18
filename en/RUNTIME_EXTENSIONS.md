# Runtime Extensions

Runtime extensions define optional objects that an implementation may add when it needs deeper execution control.

These extensions are not required for basic conformance, but they help production-grade systems preserve traceability, safety, and recovery.

## Event

An Event is a runtime state change that may require action.

Common event types:

- TaskCompleted;
- TaskFailed;
- DependencyBlocked;
- RiskRaised;
- ScopeChanged;
- ApprovalRequired;
- ApprovalGranted;
- ApprovalRejected;
- DefectFound;
- KanbanChanged;
- WorkflowFailed;
- ScheduleTriggered;
- ProfileChanged;
- PromptGenerated;
- SubAgentRequested;
- SubAgentCompleted;
- SessionClosed;
- ReleaseCompleted.

Events should trigger interpretation and action, not merely be recorded.

## Schedule

A Schedule is a recurring trigger for a governed workflow.

Schedule fields should include:

- schedule ID;
- recurrence rule;
- target workflow;
- project or profile scope;
- inputs;
- permission level;
- failure policy;
- last run;
- next run;
- owner.

Schedules may run read-only and internal-write actions by default. External, destructive, financial, or production actions require approval unless a pre-approved policy exists.

## Mission

A Mission is a phase-level objective inside a Run.

Mission fields should include:

- mission ID;
- phase;
- objective;
- owner;
- related tasks;
- dependencies;
- Done Criteria;
- checkpoints;
- risks;
- status.

Missions help group tasks without replacing task-level evidence.

## Defect

A Defect is a verified quality problem found during delivery or operation.

Recommended defect levels:

- Blocker;
- Critical;
- Major;
- Minor;
- Trivial.

Blockers must be fixed before release. Critical defects require a fix or explicit approval to carry. Major defects require impact assessment. Minor and trivial defects may be tracked with owner or closure reason.

## Budget

A Budget is an execution limit for a Run, workflow, task, agent, sub-agent, retry, exploration, context, schedule, or adapter.

Budget fields should include:

- budget type;
- limit;
- consumed amount;
- owner;
- threshold;
- over-budget action;
- approval rule.

Over-budget execution should stop exploration, protect P0 scope, reuse existing skills or artifacts, pause automation, or request approval.

## Decision

A Decision records a material choice that affects scope, architecture, quality, risk, release, or governance.

Decision fields should include:

- decision ID;
- context;
- options;
- selected option;
- rationale;
- approver or owner;
- affected objects;
- timestamp;
- reversal or review condition.

Material decisions should be traceable to Project Memory and relevant artifacts.

## Change Proposal

A Change Proposal records a proposed material change to the specification, implementation, policy, schema, skill, or governance model.

Change proposal fields should include:

- summary;
- motivation;
- proposal;
- affected concepts;
- compatibility;
- security considerations;
- examples;
- schema changes;
- alternatives.

Change proposals help keep governance evolution reviewable and reversible.
