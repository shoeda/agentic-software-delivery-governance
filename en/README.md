# Agentic Software Delivery Governance

Chinese name: **智能体团队自主交付软件项目治理规范**.

Agentic Software Delivery Governance defines how agentic teams autonomously deliver software projects under explicit governance.

It covers:

- software delivery goals, scope, runs, sessions, and delivery state;
- agentic team roles, task delegation, and controlled sub-agent work;
- prompt assembly, memory references, and output contracts;
- workflow execution, Kanban truth, task dependencies, and evidence-backed Done;
- approvals, quality gates, risk handling, recovery, and rollback;
- reusable skill evolution through review.

## File Set

- [NAMING.md](NAMING.md): official names, short forms, and public positioning.
- [CHARTER.md](CHARTER.md): why the specification exists and what it must answer.
- [SCOPE.md](SCOPE.md): in-scope, out-of-scope, and adjacent standards.
- [PRINCIPLES.md](PRINCIPLES.md): core governance principles.
- [OBJECT_MODEL.md](OBJECT_MODEL.md): standard objects and responsibilities.
- [PROCESS_MODEL.md](PROCESS_MODEL.md): delivery process from intake to retrospective.
- [GOVERNANCE_MODEL.md](GOVERNANCE_MODEL.md): evidence, approval, quality, risk, and recovery governance.
- [AGENT_ROLES.md](AGENT_ROLES.md): standard agent roles and responsibility boundaries.
- [TASK_DELEGATION.md](TASK_DELEGATION.md): governed task delegation fields, lifecycle, and Kanban mapping.
- [RUNTIME_EXTENSIONS.md](RUNTIME_EXTENSIONS.md): optional runtime objects such as events, budgets, defects, schedules, and missions.
- [GLOSSARY.md](GLOSSARY.md): shared terminology.
- [EXAMPLES.md](EXAMPLES.md): minimal examples of governed delivery and conformance.
- [CONFORMANCE.md](CONFORMANCE.md): conformance levels and claims.
- [ADOPTION.md](ADOPTION.md): adoption levels and implementation path.

## Positioning

This specification sits above low-level agent interoperability protocols and tool interfaces.

- Tool and data protocols may provide access to external systems.
- Agent-to-agent protocols may provide communication and task collaboration.
- CI/CD, issue trackers, review systems, and chat systems may provide execution and collaboration surfaces.
- AI risk frameworks may inform organizational governance.

This specification defines the software delivery governance layer that turns a software project goal into traceable, verifiable, recoverable agentic delivery.

## Normative Language

The words "must", "must not", "should", "should not", and "may" are used to distinguish required, recommended, discouraged, and optional behavior within this specification.
