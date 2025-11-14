# OctoAcme Project Management Docs

Welcome — this folder centralizes OctoAcme’s project management processes and quick links to each process document used across projects.

Overview
OctoAcme follows a lightweight, stage-gated lifecycle to move ideas into production quickly and safely: Initiation (one‑pager, stakeholders, success metrics) → Planning (kickoff, prioritized backlog, estimates, Definition of Done, release plan) → Execution (iterative development with pull request controls, CI, and QA) → Release (checklists, smoke tests, rollback playbook) → Close & Retrospective (capture learnings and tracked action items). Decision gates are used to ensure alignment before moving between stages.

Key workflows & roles
Work is managed on a project board (Backlog → Ready → In Progress → In Review → QA → Done). Pull requests should be small, reference the issue and acceptance criteria, run CI (tests & security scans), and require approvals. Core personas: Project Manager (coordinates delivery, risks, communications), Product Manager (prioritizes outcomes), Developers (implement & test), QA (validate acceptance criteria), and Stakeholders (input & approvals). Escalation flows from team triage → PM → Product Lead → Sponsor, with a separate path for security incidents.

Communication & quality practices
Cadence includes daily standups, weekly delivery syncs, sprint demos/reviews, and monthly stakeholder updates. Quality is enforced through unit/integration tests, automated security scans in CI, end‑to‑end smoke tests for critical flows, and manual QA where needed. Releases require passing CI/security checks, release notes, rollback plans, and post-deploy verification. Retrospectives convert learnings into tracked action items that are added to the backlog.

Docs in this folder
- octoacme-project-management-overview.md
- octoacme-project-initiation.md
- octoacme-project-planning.md
- octoacme-execution-and-tracking.md
- octoacme-risks-and-communication.md
- octoacme-release-and-deployment.md
- octoacme-retrospective-and-continuous-improvement.md
- octoacme-roles-and-personas.md

How to contribute
1. Open an issue using the "Add Content to Project Management Process Docs" template in .github/ISSUE_TEMPLATE/ for new or updated content.
2. Create a branch named `docs/add-readme` (or similar), add edits in `docs/`, and open a PR that references the originating issue (use "refs #<issue-number>" to link without closing).
3. Include reviewers: PM, PdM, and at least one engineering reviewer. Run CI and address any feedback before merging.

If you need a longer form README or want this file added to a different path, tell me and I’ll update the content.