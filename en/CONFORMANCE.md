# Conformance

Conformance describes how a system, workflow, or team can claim alignment with Agentic Software Delivery Governance.

## Conformance Levels

### Level 1: Object Conformance

A conforming system can represent the core objects:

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

### Level 2: Workflow Conformance

A conforming workflow can:

- build task dependency order;
- dispatch bounded tasks;
- move Kanban state;
- persist Run Memory;
- emit reviewable delivery reports.

Level 2 may move workflow state, but moving work to Done still requires evidence when Done is claimed.

### Level 3: Evidence Conformance

A conforming system enforces:

- Done Criteria;
- evidence coverage;
- reviewable artifacts;
- verification status;
- output contracts.

### Level 4: Governance Conformance

A conforming system enforces:

- approval gates;
- risk escalation;
- permission boundaries;
- quality gates;
- rollback metadata;
- recovery behavior.

### Level 5: Learning Conformance

A conforming system supports:

- skill gaps;
- skill proposals;
- skill evaluation;
- versioned skill adoption;
- skill rollback.

## Required Claims

A conformance claim should state:

- supported conformance level;
- supported objects;
- supported gates;
- evidence model;
- permission model;
- supported runtime extensions;
- system boundary;
- known limitations.

## Non-Conforming Claims

A system should not claim conformance if it:

- marks tasks Done without evidence;
- cannot inspect task state;
- allows unapproved restricted actions;
- has no approval boundary;
- has no recovery path for autonomous changes.
