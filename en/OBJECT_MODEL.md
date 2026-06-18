# Object Model

This file defines the core objects for Agentic Software Delivery Governance.

The objects in this file are the core specification objects. Optional runtime objects are defined in [RUNTIME_EXTENSIONS.md](RUNTIME_EXTENSIONS.md).

## Project

The top-level software delivery container.

Responsibilities:

- defines goal, background, scope, constraints, success criteria, and current status;
- owns active runs, sessions, workflows, Kanban state, memory references, artifact indexes, approvals, and risks.

## Run

A concrete execution instance of a delivery pipeline.

Responsibilities:

- tracks phase, execution state, tasks, dependencies, blockers, approvals, risks, artifacts, and checkpoints;
- records what changed during a delivery cycle.

## Session

A bounded orchestration window.

Responsibilities:

- loads context, selects profile, builds or resumes prompts, executes orchestration loops, persists state, and reports status.

## Profile

An operating mode for an orchestrator or specialist agent.

Responsibilities:

- defines priorities, risk tolerance, default workflows, skills, output preferences, and permission sensitivity.
- may apply to orchestrators, specialist agents, workflows, or sessions depending on the implementation.

## Agentic Team

The set of specialist agents participating in delivery.

Responsibilities:

- performs role-specific work;
- returns governed outputs, evidence, risks, memory write proposals, and artifact references.

## Agent Role

A responsibility type within an agentic team.

Responsibilities:

- defines ownership boundaries, non-responsibilities, quality expectations, collaboration rules, and escalation conditions.

## Agent

A concrete execution participant acting under one or more roles and profiles.

Responsibilities:

- accepts governed tasks;
- operates within assigned role, profile, memory, permission, and evidence boundaries.

## Task

The smallest governed unit of software delivery work.

Responsibilities:

- defines objective, owner, inputs, outputs, dependencies, Done Criteria, verification method, permissions, and required evidence;
- moves through Kanban state only when criteria and evidence allow.

## Workflow

An executable governed process.

Responsibilities:

- defines trigger, inputs, steps, actions, outputs, owner, permissions, timeout, failure policy, and audit log;
- updates Run Memory, Kanban, evidence, and reports.

## Pipeline

A reusable delivery flow made of phases and checkpoints.

Responsibilities:

- defines stages, agents, workflows, artifacts, checkpoints, failure recovery, and Done Criteria.

## Kanban Card

The visible task-state fact record.

Responsibilities:

- tracks owner, lane, priority, column, blockers, dependencies, evidence, and state transitions.

## Prompt

A versioned execution artifact.

Responsibilities:

- assembles identity, profile, memory, workflow, task, policy, skill, tool boundary, and output contract context;
- defines what an agent or adapter must produce.

## Memory

Trusted context and learning state.

Responsibilities:

- separates identity, project, run, agent, session, and learning context;
- preserves source, scope, status, freshness, and update history.

## Evidence

The proof object for Done.

Responsibilities:

- maps outputs and checks to Done Criteria;
- preserves observations, tests, logs, screenshots, review notes, release records, or other supporting artifacts.

## Approval

A governed decision gate.

Responsibilities:

- blocks actions that exceed autonomous authority;
- records decision, approver, scope, reason, timestamp, and consequences.

## Risk

A tracked condition that may affect delivery safety, quality, scope, cost, schedule, or trust.

Responsibilities:

- records severity, impact, owner, trigger, treatment plan, escalation path, and status.

## Policy

An automation and authority rule.

Responsibilities:

- defines allowed actions, restricted actions, approval requirements, quality gates, risk rules, and recovery rules.

## Checkpoint

A stage gate in a pipeline or workflow.

Responsibilities:

- evaluates readiness, quality, evidence, approval, and risk before allowing progress.

## Artifact

A delivery output or supporting record.

Responsibilities:

- records generated, modified, reviewed, tested, released, or archived materials.

## Adapter

The boundary between the governance layer and a task execution engine.

Responsibilities:

- receives governed task context;
- returns governed task result, evidence, output, memory write proposal, risk or blocker information, and recovery metadata;
- must not exceed declared permissions.

## Skill

A reusable delivery capability that may evolve through review.

Responsibilities:

- records applicable scenarios, inputs, outputs, procedure, acceptance criteria, version, evaluation, and rollback path.
