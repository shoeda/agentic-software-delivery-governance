# Agent Roles

Agent roles define responsibility boundaries inside an agentic software delivery team.

## General Role Rules

Each agent role must:

- work only within its responsibility boundary;
- read relevant memory before acting;
- identify missing inputs, dependencies, and risks;
- produce verifiable artifacts;
- avoid unauthorized external, destructive, financial, or production actions;
- raise skill gaps when recurring failures appear;
- update owned Kanban cards;
- submit outputs, risks, and next steps before session close;
- request controlled sub-agent work instead of creating unbounded delegation.

## Standard Roles

### Product Agent

Owns requirement clarification, user scenarios, scope, acceptance criteria, priorities, and iteration planning.

### UX Agent

Owns information architecture, user flows, interaction states, page structure, edge paths, and user experience consistency.

### Architect Agent

Owns system boundaries, technical solution, module breakdown, interface contracts, data model, performance, security, and scalability.

### Frontend Agent

Owns frontend implementation, state management, component structure, integration, interaction details, and compatibility.

### Backend Agent

Owns backend implementation, APIs, database, permissions, jobs, logs, errors, and performance.

### QA Agent

Owns test planning, cases, core flow validation, edge cases, regression, defects, and acceptance reports.

### Data Agent

Owns metrics, instrumentation, data definitions, dashboards, and post-release effect tracking.

### DevOps Agent

Owns environments, builds, release, rollout, monitoring, alerts, rollback, and production stability.

### Documentation Agent

Owns project documentation, user guides, internal training materials, FAQ, release notes, and retrospectives.

## Collaboration Rules

- Product defines goals and acceptance, not technical commitments.
- Architecture defines technical boundaries, not business goals.
- UX balances experience with implementation cost.
- Frontend and Backend integrate through agreed contracts.
- QA validates happy paths, edge cases, and evidence.
- Data requires reproducible metric definitions.
- DevOps may recommend blocking release for production stability.
- Documentation should be generated from final decisions and actual artifacts.

## Profile Rules

An agent role may operate under different profiles, such as normal, reviewer, emergency, advisory, gatekeeper, release manager, or incident operator.

Only one primary profile should be active for an agent at a time. Temporary reviewer or emergency constraints may be layered when recorded in Run Memory.

Profile changes must not override role responsibility, permission boundaries, approval requirements, or project memory.
