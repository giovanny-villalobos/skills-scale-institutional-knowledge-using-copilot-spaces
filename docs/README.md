# OctoAcme Project Management Docs

Welcome to the OctoAcme project management knowledge base. This README guides you through our standardized processes for delivering projects with clarity, alignment, and measurable outcomes.

## Quick Overview

OctoAcme follows a structured five-phase project lifecycle designed to deliver customer value through iterative, data-informed decision-making. Projects begin with **Initiation**, where teams validate business need, align stakeholders, and create a lightweight Project One-pager defining the problem, goals, success metrics, and resource requirements. Once approved, the **Planning** phase breaks work into shippable increments, establishes acceptance criteria, and builds a prioritized backlog with clear ownership. During **Execution & Tracking**, teams follow a daily standup rhythm, use project boards with standardized columns (Backlog, Ready, In Progress, In Review, QA, Done), and conduct weekly delivery syncs and demos. **Release & Deployment** is governed by comprehensive checklists that ensure smoke testing, security scanning, and rollback planning before moving to production. Finally, **Retrospectives & Continuous Improvement** capture learnings after each sprint or milestone, converting insights into actionable improvements tracked with clear owners and due dates.

## Core Principles

OctoAcme's project management is built on these core principles:
- **Customer-first**: Prioritize customer value and usability
- **Iterative delivery**: Deliver small, testable increments
- **Clear ownership**: Each project has a named Project Manager (PM) and Product Lead
- **Data-informed decisions**: Measure impact and iterate based on evidence
- **Psychological safety**: Encourage feedback and learning

## Roles & Responsibilities

OctoAcme's delivery model centers on three core personas working in close collaboration:

- **Project Managers (PMs)** coordinate delivery activities, manage schedules and risks, facilitate key meetings, maintain documentation, and drive transparent status reporting to stakeholders through escalation paths (team-level → PM → Product Lead → Sponsor).

- **Product Managers (PdMs)** define outcomes, prioritize the backlog based on customer value, and measure success against agreed metrics.

- **Developers** implement features meeting acceptance criteria, collaborate on design and testability, write and maintain tests, and help identify technical risks.

For detailed role definitions, see [Roles and Personas](./octoacme-roles-and-personas.md).

## Project Lifecycle Phases

### 1. [Initiation](./octoacme-project-initiation.md)
Validate business need, align stakeholders, and approve planning.
- Confirm business need and measurable outcome
- Identify stakeholders & champions
- Create Project One-pager with problem statement, goals, and success metrics
- **Decision Gate**: Move to planning when success metrics are clear, stakeholders align, and team availability is confirmed

### 2. [Planning](./octoacme-project-planning.md)
Break work into shippable increments, estimate scope, and build the roadmap.
- Conduct project kickoff with stakeholders and delivery team
- Create prioritized backlog with acceptance criteria
- Estimate scope using T-shirt sizing or story points
- Define Definition of Done (DoD) and release milestones
- Identify dependencies and integration points

### 3. [Execution & Tracking](./octoacme-execution-and-tracking.md)
Deliver features through daily standups, demos, and quality gates.
- **Team Rhythm**: Daily standups (15 min), weekly delivery syncs, sprint/milestone demos
- Use project boards (e.g., GitHub Projects) with standardized columns
- Enforce PR workflow: small PRs (≤400 lines), automated tests/linting, minimum one approval
- Maintain quality through unit tests, integration tests, and smoke tests
- Escalate blockers: Level 1 (team triage) → Level 2 (PM + Product Lead) → Level 3 (Sponsor)

### 4. [Release & Deployment](./octoacme-release-and-deployment.md)
Move features to production safely with checklists and rollback plans.
- **Pre-release**: All acceptance criteria met, CI and security scans passing, release notes drafted
- **Deployment Checklist**: Backup/snapshot, staging smoke tests, production deploy, post-deploy verification
- **Rollback & Incident Playbook**: Trigger incident response, rollback if necessary, triage root cause
- Announce release to stakeholders and support

### 5. [Risk Management & Communication](./octoacme-risks-and-communication.md)
Identify and monitor risks; keep stakeholders informed throughout the project.
- Maintain Risk Register: ID, description, impact/likelihood, owner, mitigation plan, status
- **Communication Cadence**: Weekly PM-PdM syncs, twice-weekly standups, monthly stakeholder updates
- Use standardized status template: Progress, next steps, risks, decisions needed
- Escalation paths: Team-level → PM → Product Lead → Sponsor

### 6. [Retrospective & Continuous Improvement](./octoacme-retrospective-and-continuous-improvement.md)
Capture learnings and convert them into actionable improvements.
- Hold retrospectives after each sprint, release, or important milestone
- Structure: What went well, what could improve, action items with owners and due dates
- Timebox: 45–75 minutes depending on team size
- Track improvements in backlog with clear owners and success criteria

## Quality Assurance & Delivery Standards

Quality is embedded throughout OctoAcme's delivery practices:

- **Pull Request Workflow**
  - Small PRs (≤400 lines when possible)
  - Clear issue links and acceptance criteria in descriptions
  - Automated tests and linting in CI before requesting review
  - Minimum one approval required before merging

- **Testing Strategy**
  - Unit tests for new logic
  - Integration tests where applicable
  - End-to-end smoke tests for critical flows before release
  - Security scanning in CI
  - Manual QA for feature acceptance when needed

- **Metrics & Observability**
  - Track velocity and burndown
  - Monitor success metrics identified in Project One-pager
  - Use dashboards for key signals (errors, latency, usage)
  - Review metrics in weekly PM syncs

## Communication Strategy

OctoAcme maintains consistent, role-specific communication to ensure alignment:

- **Weekly Syncs**: PM + PdM alignment on progress, risks, and decisions
- **Twice-Weekly Standups**: Delivery team daily progress, blockers, dependencies
- **Monthly Stakeholder Updates**: Executive and cross-functional updates using standardized templates
- **Ad-hoc Escalations**: Immediate communication for business-impacting issues
- **Single Source of Truth**: Project README or release documentation for status and decisions

**Status Update Template**:
- Progress this week
- Next steps
- Risks & blockers
- Ask / decisions needed

## Reference Material

- [Project Management Overview](./octoacme-project-management-overview.md) — Principles, roles, key artifacts, and communication cadence
- [Roles and Personas](./octoacme-roles-and-personas.md) — Detailed definitions of Developers, Product Managers, Project Managers, and stakeholders

## Getting Started

**New to OctoAcme processes?**

1. Start with the [Project Management Overview](./octoacme-project-management-overview.md) to understand core principles and roles
2. Navigate to the phase that matches your current work using the **Project Lifecycle Phases** section above
3. Refer to the detailed process documents as needed for checklists, templates, and guidance

**Quick Links by Role**:
- **Project Managers**: Start with [Project Initiation](./octoacme-project-initiation.md) and [Execution & Tracking](./octoacme-execution-and-tracking.md)
- **Product Managers**: See [Project Planning](./octoacme-project-planning.md) and [Retrospective & Continuous Improvement](./octoacme-retrospective-and-continuous-improvement.md)
- **Developers**: Review [Execution & Tracking](./octoacme-execution-and-tracking.md) and [Release & Deployment](./octoacme-release-and-deployment.md)
- **All Roles**: Consult [Risk Management & Communication](./octoacme-risks-and-communication.md) for escalation paths and status updates
