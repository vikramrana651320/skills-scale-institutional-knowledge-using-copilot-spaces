# OctoAcme Project Management Docs

This folder contains OctoAcme's project management process documents. The files here capture how we initiate, plan, execute, release, and continuously improve work so contributors and new team members can quickly find and use our processes.

## Brief overview of project management processes
OctoAcme follows an iterative, outcome-driven lifecycle that emphasizes small, measurable deliveries and clear ownership. Projects start with a one‑pager that defines the problem, success metrics, stakeholders, and a high‑level timeline. Once approved, teams move into planning where work is broken into a prioritized backlog with acceptance criteria and estimates, and a release plan and Definition of Done are established.

Execution uses a project board with standard columns (Backlog → Ready → In Progress → In Review → QA → Done) and a lightweight PR workflow: keep changes small, include acceptance criteria, run automated tests and linters in CI, and require at least one approval before merging. Releases are classified (patch, minor, major) and follow pre‑release checks (smoke tests, security scans, rollback plan); post‑release verifications and retrospectives capture learnings and continuous improvement actions.

Roles and communication are explicit: Product Managers define outcomes and success metrics, Project Managers coordinate schedules, risks, and stakeholder communication, Developers implement and test, and QA validates acceptance criteria. The team keeps a regular cadence (daily standups for blockers, weekly delivery syncs, and monthly stakeholder updates) with a clear escalation path from team triage → PM → Product Lead → Sponsor. Quality is enforced via unit/integration tests, end‑to‑end smoke tests for critical flows, CI security scanning, and manual QA as needed.

## Process documents
- docs/octoacme-project-management-overview.md
- docs/octoacme-project-initiation.md
- docs/octoacme-project-planning.md
- docs/octoacme-execution-and-tracking.md
- docs/octoacme-release-and-deployment.md
- docs/octoacme-retrospective-and-continuous-improvement.md
- docs/octoacme-risks-and-communication.md
- docs/octoacme-roles-and-personas.md

## How to use
- To propose changes to these process docs, open an issue using the “Add Content to Project Management Process Docs” template in .github/ISSUE_TEMPLATE/.
- For urgent clarifications, contact the Project Manager for the specific project.
- Keep this README updated with any new process documents or cross-links.

## Acceptance criteria for this README
- Content aligns with existing process docs
- Improves discoverability and onboarding
- Links to each process document in the docs/ folder
