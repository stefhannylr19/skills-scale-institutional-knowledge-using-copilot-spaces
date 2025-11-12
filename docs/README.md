# OctoAcme Project Management Docs (README)

This README provides a single entry point to OctoAcme's project management documentation. It summarizes core processes, roles, communication rhythms, and quality practices, and links to the detailed process documents in this docs/ folder. Use this page for quick onboarding and as the single source-of-truth for project process guidance.

## Summary of Project Management Processes
OctoAcme manages work through an iterative lifecycle: Initiation (validate problem and success metrics), Planning (create a prioritized, testable backlog and release plan), Execution & Tracking (small increments, PR + CI discipline, visible board workflow), Release & Deployment (pre-release checks, rollback plan, post-deploy verification), and Retrospective/Continuous Improvement (timeboxed reviews and tracked action items). Projects use a project board with columns Backlog → Ready → In Progress → In Review → QA → Done and favor small, well-scoped PRs linked to issues with automated CI and at least one approver.

Roles are explicit to reduce single-person dependencies: Project Manager (PM) coordinates delivery, schedules, risks, and communications; Product Manager (PdM) defines outcomes and prioritizes the backlog; Developers implement and test; QA validates acceptance criteria; Stakeholders provide inputs and approvals. Each project should have named PM and Product Lead ownership.

Communication cadence includes daily standups, weekly delivery syncs, regular demos, weekly PM/PdM alignment, and monthly stakeholder updates, with a clear escalation path for blockers and incidents. Quality assurance combines automated unit, integration, and smoke tests and security scanning in CI with manual QA as needed. Risks are tracked in a Risk Register and reviewed regularly. Retrospectives produce prioritized action items that are added to the backlog for continuous improvement.

## Documentation Links
- docs/octoacme-project-management-overview.md
- docs/octoacme-project-initiation.md
- docs/octoacme-project-planning.md
- docs/octoacme-execution-and-tracking.md
- docs/octoacme-risks-and-communication.md
- docs/octoacme-release-and-deployment.md
- docs/octoacme-retrospective-and-continuous-improvement.md
- docs/octoacme-roles-and-personas.md

---

This README is intended as the entry point for OctoAcme process docs. Refer to the linked documents for templates, checklists, and detailed workflows.
