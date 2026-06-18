# Glossary

This glossary defines shared terms used by Agentic Software Delivery Governance.

## Core Terms

| Term | Meaning |
|---|---|
| Project | The top-level software delivery container with goal, scope, constraints, success criteria, state, risks, approvals, and artifacts. |
| Run | One concrete execution instance of a delivery pipeline. |
| Session | A bounded orchestration window that loads context, executes work, persists state, and reports status. |
| Profile | An operating mode that defines priorities, permissions, risk tolerance, workflows, skills, and output preferences. |
| Agentic Team | The set of agents participating in governed software delivery. |
| Agent Role | A responsibility type inside an agentic team. |
| Agent | A concrete execution participant acting under one or more roles and profiles. |
| Task | The smallest governed, executable, verifiable, and traceable unit of delivery work. |
| Workflow | An executable governed process with trigger, steps, permissions, outputs, failure policy, and audit log. |
| Pipeline | A reusable delivery flow made of stages and checkpoints. |
| Kanban Card | A visible task-state fact record. |
| Prompt | A versioned execution artifact assembled from identity, profile, memory, workflow, task, policy, skills, tool boundaries, and output contract. |
| Memory | Governed trusted context, separated into identity, project, run, agent, session, and learning layers. |
| Evidence | The proof object that maps outputs and checks to Done Criteria. |
| Approval | A governed decision gate for actions that exceed autonomous authority. |
| Risk | A tracked condition that may affect delivery safety, quality, scope, cost, schedule, or trust. |
| Policy | An automation and authority rule. |
| Checkpoint | A stage gate that evaluates readiness, quality, evidence, approval, and risk before progress. |
| Artifact | A delivery output or supporting record. |
| Adapter | The boundary between the governance layer and a task execution engine. |
| Skill | A reusable delivery capability that evolves through review, evaluation, versioning, and rollback. |

## Runtime Extension Terms

| Term | Meaning |
|---|---|
| Event | A runtime state change that may require interpretation and action. |
| Schedule | A recurring trigger for a governed workflow. |
| Mission | A phase-level objective inside a Run. |
| Defect | A verified quality problem found during delivery or operation. |
| Budget | An execution limit for a Run, workflow, task, agent, sub-agent, retry, exploration, context, schedule, or adapter. |
| Decision | A material choice that affects scope, architecture, quality, risk, release, or governance. |
| Change Proposal | A proposed material change to the specification, implementation, policy, schema, skill, or governance model. |

## Done

Done is a verified delivery state. A task is not Done merely because execution stopped or a Kanban card moved. Done requires matching output, satisfied Done Criteria, and supporting Evidence.

## Evidence-Backed Delivery

Evidence-backed delivery means progress is based on reviewable proof rather than agent assertion alone.
