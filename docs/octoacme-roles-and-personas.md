# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises.

---

## Developers

### Role Summary
Developers design, build, test, and deliver software components. They collaborate with product and project leads to implement features that meet acceptance criteria and quality standards.

### Responsibilities
- Implement features and fixes to meet acceptance criteria
- Write and maintain tests and documentation
- Participate in design and code reviews
- Assist in estimating and planning work
- Help identify technical risks and propose mitigations

### Goals
- Deliver reliable, maintainable code
- Reduce cycle time from idea to production
- Maintain high test coverage and observability

### Typical Communication
- Daily standups and sprint planning
- PR descriptions and code review comments
- Technical design docs when needed

---

## Product Managers

### Role Summary
Product Managers define what should be built to deliver customer and business value. They own the product vision, prioritize the backlog, and measure outcomes.

### Responsibilities
- Define problem statements and success metrics
- Prioritize the roadmap and backlog
- Collaborate with stakeholders and engineering on trade-offs
- Validate solutions through user research and metrics

### Goals
- Maximize customer value and impact
- Make clear, data-driven prioritization decisions
- Ensure product-market fit and usability

### Typical Communication
- Weekly alignment with PM and engineering leads
- Roadmap updates and stakeholder briefings
- Acceptance criteria and feature specs

---

## Project Managers

### Role Summary
Project Managers coordinate delivery activities, manage schedules, risks, and communications. They enable the team to deliver on commitments efficiently.

### Responsibilities
- Create and maintain project plans and timelines
- Manage risks, dependencies, and resource constraints
- Facilitate meetings (kickoff, planning, retrospectives)
- Ensure consistent project documentation and status reporting
- Coordinate cross-team and stakeholder communication

### Goals
- Deliver projects on time and within scope
- Minimize unplanned work and escalations
- Maintain transparency and alignment across stakeholders

### Typical Communication
- Weekly status updates and stakeholder reports
- Risk registers and decision logs
- Coordination via project boards and meeting facilitation

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

---

## Additional Personas

The following additional personas are recommended for inclusion when initiatives are cross-functional, complex, or require stronger operational ownership. Each entry includes a short role summary, core responsibilities, and how the persona typically interacts with existing roles.

1) Technical Program Manager (TPM)
- Role Summary: Drives cross-team coordination for complex technical programs, manages program-level schedule and dependencies, and translates roadmap goals into integrated delivery plans.
- Responsibilities:
  - Maintain program timeline and cross-team dependency map
  - Host integration and dependency planning meetings
  - Track program risks and mitigation plans
- Interactions:
  - Works with PM and PdM to align milestones and scope
  - Coordinates with Engineering Managers, SRE, and QA to resolve integration issues
  - Escalates program-level blockers during weekly syncs

2) Delivery Lead / Release Manager
- Role Summary: Owns release readiness and the release process for a given milestone or product line.
- Responsibilities:
  - Prepare and run release checklists (readiness, rollback, communications)
  - Schedule deployments and coordinate release windows
  - Validate release artifacts (notes, migrations, runbooks)
- Interactions:
  - Works with Developers, QA, SRE, and PM to confirm readiness
  - Notifies stakeholders and Support about release timing and impact
  - Updates release notes and deployment status

3) Engineering Manager (EM)
- Role Summary: Leads team-level delivery and people management; ensures team capacity and code quality.
- Responsibilities:
  - Set and manage team capacity and sprint commitments
  - Coach engineers, conduct performance and growth-related activities
  - Promote engineering best practices and code health
- Interactions:
  - Aligns priorities with PM and TPM
  - Supports developers with design and technical risk mitigation
  - Participates in retrospectives and capacity planning

4) Site Reliability / On-call Engineer (SRE)
- Role Summary: Ensures service reliability, on-call coverage, monitoring, and operational runbooks.
- Responsibilities:
  - Define and maintain SLOs/SLIs and monitoring for services
  - Participate in incident response and postmortems
  - Advise on operational impact during planning
- Interactions:
  - Provides input during planning about operational costs and observability
  - Collaborates with Developers for post-deploy verifications and incident remediation
  - Works with Release Manager on deployment safety checks

5) Security & Compliance Lead
- Role Summary: Responsible for security reviews, risk assessment, and compliance requirements for projects.
- Responsibilities:
  - Conduct threat models and security reviews
  - Triage vulnerabilities and recommend fixes
  - Ensure compliance checklists are completed where required
- Interactions:
  - Reviews designs and PRs for security implications
  - Escalates critical findings to PM/PdM and Product Lead
  - Coordinates with SRE for secure deployment and monitoring practices

6) UX Researcher / Product Designer
- Role Summary: Drives user-centered design, accessibility, and usability validation.
- Responsibilities:
  - Conduct user research and usability testing
  - Produce design assets and accessibility guidance
  - Define user-facing acceptance criteria related to UX
- Interactions:
  - Works with PdM to define success metrics tied to user outcomes
  - Collaborates with Developers and QA during implementation and validation
  - Supports demos and stakeholder presentations with design rationale

7) Data Analyst / Metrics Owner
- Role Summary: Owns measurement plans, instrumentation, and product analytics for the project.
- Responsibilities:
  - Define KPIs and measurement plans
  - Ensure instrumentation is implemented and validated
  - Produce dashboards and post-release analysis
- Interactions:
  - Collaborates with PdM to set success metrics
  - Works with Developers to ensure correct event tracking
  - Reports results to stakeholders and informs iteration decisions

8) Support / Customer Success Liaison
- Role Summary: Represents customer and support signals in the project lifecycle.
- Responsibilities:
  - Surface customer issues and prioritize support-facing bugs
  - Validate fixes and provide real-world verification
  - Assist with customer-facing communications related to incidents and releases
- Interactions:
  - Works with PM and PdM to feed customer impact into backlog prioritization
  - Coordinates with Developers and QA to verify fixes
  - Partners with Release Manager for customer notices

9) QA Lead / Test Owner
- Role Summary: Sets test strategy, automation priorities, and provides final QA sign-off.
- Responsibilities:
  - Define test strategy and test coverage goals
  - Prioritize automation and manual testing for critical flows
  - Sign off on acceptance criteria and release readiness
- Interactions:
  - Coordinates with Developers and PM to ensure Definition of Done is met
  - Works with Release Manager to validate pre-release and post-release checks
  - Maintains test plans and regression suites

---

How these additions improve outcomes
- Clarifies ownership so escalations and decisions route to the right role quickly
- Reduces handoff friction by documenting expected interactions and deliverables
- Improves risk management by ensuring SRE/Security/QA are consulted early
- Enables better measurement and iteration by assigning a metrics owner

Proposed next steps
- Add an "Additional Personas" section (this change) to docs/octoacme-roles-and-personas.md
- Add a short persona checklist (new file) that describes how to add a persona and who must review it
- Review updates with PM, PdM, Engineering Leads, Security, and SRE before merging
