# Process Model

The process model defines how an agentic team turns a software project goal into governed delivery.

## 1. Intake

The team records:

- objective;
- target users, systems, or stakeholders;
- success criteria;
- constraints;
- known risks;
- required approvals.

## 2. Scope

The team separates:

- P0 required delivery;
- P1 important follow-up;
- P2 optional enhancement;
- explicit out-of-scope items.

Scope must be visible before execution begins.

## 3. Plan

The team creates:

- delivery pipeline;
- task graph;
- role assignment;
- dependency map;
- Done Criteria;
- evidence requirements;
- approval gates;
- risk and recovery plan.

## 4. Assemble Prompt

The orchestrator assembles the effective prompt from:

- identity and profile;
- relevant memory;
- workflow and task context;
- policies and gates;
- required skills;
- tool boundaries;
- output contract.

## 5. Dispatch

The orchestrator dispatches governed tasks to specialist agents, sub-agents, workflows, or adapters.

Each dispatched task must include:

- objective;
- inputs;
- output contract;
- memory references;
- permission boundary;
- dependencies;
- Done Criteria;
- required evidence.

## 6. Execute

Agents, workflows, or adapters perform bounded work and return governed results.

Results must include:

- status;
- outputs;
- evidence;
- memory write proposal;
- risks or blockers;
- artifact references;
- rollback or recovery metadata when applicable.

## 7. Verify

The orchestrator verifies:

- evidence covers Done Criteria;
- outputs match the contract;
- risks are accepted, mitigated, or escalated;
- required approvals are complete;
- quality gates pass;
- recovery path is sufficient for the action type.

## 8. Advance

Only verified work can advance delivery state.

Advancement may:

- move a task to Review, Verify, Done, Blocked, or Rework;
- update Run Memory;
- update Kanban state;
- trigger dependent tasks;
- trigger approval, risk, defect, or recovery workflows.

## 9. Release

Release requires:

- completed P0 scope;
- passing verification;
- accepted or resolved high-risk items;
- explicit release approval when required;
- rollback or recovery plan;
- monitoring or post-release observation plan.

## 10. Retrospect

The team records:

- what was delivered;
- what evidence supported Done;
- what risks, defects, or recoveries occurred;
- which memories should be retained;
- which skills should be proposed, improved, or retired.
