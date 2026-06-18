# Task Delegation

Task delegation defines how governed work is assigned to specialist agents, sub-agents, workflows, or adapters.

## Delegation Principle

A delegated task must be executable, verifiable, and traceable.

Do not delegate a task if it lacks:

- clear objective;
- sufficient input or explicit assumptions;
- verifiable output;
- Done Criteria;
- dependency statement;
- permission boundary;
- failure policy.

## Delegation Fields

Each delegated task should define:

- task ID;
- target agent, workflow, sub-agent, or adapter;
- mission or phase objective;
- context;
- objective;
- inputs;
- expected outputs;
- dependencies;
- constraints;
- permissions;
- memory references;
- Done Criteria;
- verification method;
- evidence requirements;
- failure policy;
- deadline or budget;
- Kanban card.

## Lifecycle

A delegated task may move through:

- Drafted;
- Delegated;
- Accepted;
- InProgress;
- Submitted;
- Verifying;
- Rework;
- Done;
- Blocked;
- Cancelled.

## Kanban Mapping

Each delegated task should map to one Kanban card.

Recommended state mapping:

- Drafted -> Backlog;
- Delegated or Accepted -> Ready;
- InProgress -> InProgress;
- Submitted -> Review;
- Verifying -> Verify;
- Rework -> InProgress;
- Done -> Done;
- Blocked -> Blocked;
- Cancelled -> Archived.

Done requires evidence.

## Rework

Rework is required when output:

- violates Done Criteria;
- lacks evidence;
- violates constraints;
- affects P0 scope without approval;
- introduces high risk;
- conflicts with Project Memory.

Repeated rework beyond the retry budget should trigger escalation or replanning.

## Sub-Agent Delegation

Specialist agents may request sub-agent help, but final creation authority remains with the orchestrator.

A sub-agent request should include:

- origin agent;
- requested sub-agent type;
- reason;
- scope;
- inputs;
- expected outputs;
- Done Criteria;
- verification method;
- memory read scope;
- memory write scope;
- tool permissions;
- budget;
- deadline;
- recursion permission;
- retirement condition;
- risks.

Sub-agent output cannot merge into parent work without evidence and review.
