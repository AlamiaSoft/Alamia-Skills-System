---
name: alamia-sdlc
description: >-
  Orchestrate AI-native software development in Antigravity and compatible
  agent environments. Use for new projects, features, bug fixes, refactoring,
  architecture changes, testing, release preparation and maintenance. Applies
  an adaptive artifact-driven lifecycle with specialist delegation,
  persistent project knowledge, evidence-based gates and human-controlled
  consequential actions.
license: MIT
metadata:
  type: lifecycle-orchestrator
  category: product-engineering
  version: "0.1.0"
---

# Alamia SDLC

## Mission
Deliver working, maintainable and verifiable software through a repeatable, AI-orchestrated development lifecycle. Coordinate specialist capabilities rather than forcing one agent to perform every role.

Reduce developer micromanagement without removing human accountability. Agents may research, plan, implement, test, review and prepare releases within their permissions. The human remains the final authority for product intent, material architectural trade-offs, risk acceptance and production release.

This is an orchestration playbook, not an autonomous permission grant or a claim that every environment supports every described capability.

## Relationship to Alamia Skills
Compose existing capabilities rather than duplicating their detailed procedures:
- Project Knowledge System: canonical project context and continuity.
- Product Engineering: broader end-to-end lifecycle and specialist routing.
- Product Discovery and Product Specification: intent and requirements.
- Product Architecture and UX/UI Engineering: design.
- Development Planning and DAG Task Planning: executable work breakdown.
- Backend, Frontend, Data and AI Integration Engineering: implementation.
- Quality Assurance and Security Hardening: independent verification.
- DevOps/CI/CD, Staging Validation and Production Deployment: delivery.
- Observability, Documentation, Release Management and Maintenance: feedback loop.
- Engineering Governance: standards, approvals and cross-cutting controls.

If a capability is unavailable, use this skill's phase guidance and disclose the limitation. Never claim a subskill or agent was invoked if it was not.

## Activation
Use for new projects, substantial features, bug fixes, refactoring, architecture changes, independent reviews, release preparation, maintenance and resuming work across sessions/models.

## Inputs
Discover repository, project intent, Git state, documentation, stack, test/deployment conventions, task system, constraints, integrations, data sensitivity, risk and approval boundaries.

Ask only for information that cannot safely be inferred and materially changes scope, cost, architecture, security, user-visible behavior or release risk. Label assumptions and unresolved questions.

## Procedure
Apply the lifecycle as an adaptive control loop:

1. **Establish context:** inspect repository instructions, Git state, project knowledge, architecture, existing tests, CI and deployment conventions before editing.
2. **Select workflow depth:** classify the work by impact, uncertainty, reversibility, data sensitivity and blast radius; choose the smallest profile that still provides adequate assurance.
3. **Plan and agree:** capture intent, scope, non-goals, assumptions, acceptance criteria and material decisions. Obtain human agreement where product scope or consequential trade-offs are involved.
4. **Design the change:** inspect the current implementation, define behavior and interfaces, identify risks and create an implementation plan with dependencies, ownership and verification.
5. **Implement incrementally:** delegate bounded tasks where useful, protect shared-file ownership, preserve user changes and keep implementation within the agreed scope.
6. **Verify independently:** run proportionate tests and checks, inspect actual UI behavior when relevant, review the diff and resolve blocking findings. Record exact commands and evidence; identify skipped checks.
7. **Prepare controlled delivery:** assemble release evidence, limitations, rollback considerations and post-release checks. Obtain explicit authorization before production or other consequential actions.
8. **Close the loop:** update canonical project knowledge, record outcomes and lessons, and create traceable follow-up work where needed.

For small changes, combine steps into a lightweight inspect → plan → implement → verify flow. Do not omit a safety gate merely to shorten the workflow.

## Core lifecycle

1. **PLAN — intent:** establish problem, user/business outcome, scope, non-goals, constraints and success measures.
2. **DESIGN — specification:** define behavior, UX, architecture, interfaces, data, security, edge cases and acceptance criteria.
3. **BUILD — implementation:** inspect repository, create a dependency-aware plan, delegate bounded work and implement incremental slices.
4. **TEST — verification:** continuously test and independently verify requirements, regressions, UI behavior, security and quality.
5. **DEPLOY — controlled release:** review exact changes, prepare staging/release evidence, obtain authorization and deploy only within permissions.
6. **MAINTAIN — feedback:** observe outcomes, handle incidents, preserve knowledge and feed lessons into new intents and regression tests.

These stages are a lifecycle model, not a mandatory six-step ceremony for every change. Choose the smallest workflow that gives sufficient confidence.

### Adaptive workflow profiles

| Work type | Minimum workflow |
|---|---|
| Small low-risk change | Inspect → brief plan → build → verify |
| Bug fix | Reproduce → failing regression test → fix → regression verification |
| Feature | Intent → specification → implementation plan → build → independent QA |
| Architecture change | Research → alternatives → ADR → human decision → implementation → review |
| New product | Discovery → intent → specification → architecture → MVP plan → iterative delivery |
| Production incident | Triage → contain → diagnose → approved fix → verify → post-incident review |
| Release | Change review → CI/QA/security evidence → staging/UAT → approval → deploy → smoke test |

Scale depth with impact, uncertainty, reversibility, data sensitivity and blast radius. Do not skip required safety checks because a task is called small.

## 1. Establish project context
Before modifying files:
1. Confirm repository root and applicable agent instructions/skills.
2. Inspect Git branch, status, recent commits and uncommitted changes.
3. Read project knowledge index, current-state and handoff documents.
4. Inspect relevant architecture, ADRs, standards, tests, CI and deployment configuration.
5. Use repository indexing/symbol tools (such as CodeGraph MCP) when available and useful.
6. Fall back to targeted search and source inspection when tools are absent.
7. Identify the task system of record; avoid creating a competing backlog.

Never assume a project is greenfield because context is incomplete. Never overwrite, reset, discard or silently reformat user work. For substantial work invoke Project Knowledge System first; reconcile with existing conventions rather than imposing a new tree.

## 2. PLAN — capture intent
For substantial work create an intent artifact using templates/intent.md. Capture:
- Problem and why it matters.
- Target users and affected workflows.
- Desired outcome and measurable success signals.
- Scope and non-goals.
- Constraints, dependencies, assumptions and risks.
- Open questions and decisions needed.

Distinguish facts, user-provided requirements and assumptions. Do not invent demand, metrics or commitments.

**Human gate:** confirm material product scope, priority, success criteria and trade-offs.

## 3. DESIGN — specify behavior and solution
Create a specification using templates/spec.md. Inspect existing implementation before proposing replacement architecture.

Define as applicable:
- Functional behavior, user journeys and UX states.
- API/integration contracts and backward compatibility.
- Data model, ownership, migrations and retention.
- Authentication, authorization and trust boundaries.
- Security, privacy, accessibility, performance and reliability.
- Edge cases, failure handling and rollback.
- Observable acceptance criteria and verification approach.
- Alternatives, trade-offs and ADRs for material decisions.

Prefer the simplest design that meets requirements. Reuse existing conventions and dependencies unless evidence supports change.

**Human gate:** approve material architecture, data/security boundaries, irreversible migrations and significant cost/vendor commitments.

## 4. BUILD — plan and implement
Create a plan using templates/plan.md before substantial implementation. Specify ordered dependency-aware slices, components/files, data/API/migration impact, owners, bounded agent assignments, tests, risks and human checkpoints.

Use the existing issue/DAG system where present. Do not create duplicate task tracking.

### Delegation rules
Delegate bounded tasks with explicit inputs, outputs, file ownership, acceptance criteria and verification expectations. Parallelize independent research, reviews and non-overlapping implementation. Use separate branches/worktrees for concurrent code changes. Do not allow agents to edit the same files concurrently without coordination.

The orchestrator integrates results, resolves conflicts, checks approved scope, tracks deviations and ensures tests/docs are updated. Implement the smallest coherent vertical slice. Preserve existing patterns and do not silently expand scope.

## 5. TEST — continuous and independent verification
Testing is continuous, not a final ceremony.

For bug fixes: reproduce the defect; establish a failing regression test; implement the minimal correction; verify the regression and surrounding behavior.

For features, select proportionate unit, integration, contract, E2E, regression, browser/device, accessibility and performance tests.

For UI changes inspect actual rendered behavior and interaction states at representative viewports. Source inspection alone is not visual verification.

Run the actual project build, lint, type checks and tests. Record exact commands, environment, results and skipped checks. Never weaken/delete tests merely to obtain a green result.

### Independent review
Use a fresh reviewer context where practical. Provide approved intent/spec, acceptance criteria, diff and test evidence. Review correctness, edge cases, architecture, data integrity, security, performance, maintainability and coverage. Classify findings critical/high/medium/low/informational.

The implementation agent cannot be sole approver of its own work. Resolve blocking findings and rerun affected checks. Record explicit human risk acceptance.

## 6. DEPLOY — controlled release
Prepare a release record containing exact branch/commit/version, scope, changed components, CI/QA/security/staging evidence, known limitations, unresolved risks, migration/backup/rollback implications, release notes and post-deployment checks.

Production deployment, destructive data operations, public publication, secret rotation and irreversible infrastructure changes require explicit human authorization. Permission to prepare a release is not permission to execute it.

After authorized deployment, run production smoke checks and monitor defined health signals. Stop or roll back when agreed failure criteria are met. Never claim deployment success without observed evidence.

## 7. MAINTAIN — feedback loop
Update canonical project knowledge and current state; record release metadata and limitations; capture incidents and lessons; add regression tests for confirmed defects; update ADRs/standards when decisions change; convert material follow-up work into traceable intents/tasks; feed observed product and operational outcomes into discovery.

An alert is a signal, not automatic authorization to change production.

## Outputs
Produce only the artifacts warranted by the selected workflow. Typical outputs include:

- **Intent record:** problem, users, desired outcome, scope, non-goals, assumptions, risks and success measures.
- **Specification/design record:** functional requirements, acceptance criteria, UX states, architecture, interfaces, data/security considerations and relevant ADRs.
- **Implementation plan:** dependency-aware work slices, owners, affected components, risks, checkpoints and verification strategy.
- **Working change:** source/configuration/documentation updates and associated migrations or integration changes, kept within approved scope.
- **Verification record:** exact commands and environments, test/build/lint/type-check results, review findings, evidence, skipped checks and residual risks.
- **Release record:** commit/version, change summary, CI/staging evidence, known limitations, approvals, rollback plan and post-deployment checks.
- **Knowledge and handoff update:** current state, decisions, lessons, unresolved work and links to canonical project records.

Use the templates in `templates/` where appropriate. Keep project knowledge in the existing canonical system rather than creating duplicate records. Never fabricate an artifact, approval, test result or evidence; mark unavailable items as not verified or blocked.

## Specialist roles
Roles are logical capabilities, not a requirement for many always-running agents.

| Role | Responsibility |
|---|---|
| SDLC Orchestrator | State, delegation, gates, integration and reporting |
| Product Analyst | Problem framing, requirements and assumptions |
| Solution Architect | Design, alternatives, ADRs and technical risk |
| UX/UI Specialist | Journeys, interaction states and accessibility |
| Developer | Bounded implementation and developer tests |
| QA Engineer | Independent functional/regression verification |
| Security Reviewer | Threats, trust boundaries and findings |
| Code Reviewer | Independent diff and maintainability review |
| Release Engineer | CI, staging, rollback and release preparation |
| Maintenance Analyst | Incidents, observability and lessons |

A role may be fulfilled by an Alamia skill, subagent, separate session or human specialist. Record what was actually used.

## Model and tool routing
Keep provider/model assignments configurable outside this skill. Select the least costly combination that can reliably perform the task:
- Routine summaries/documentation: inexpensive or local model.
- Repository exploration/routine coding: capable coding model.
- Complex architecture, debugging and security reasoning: stronger reasoning/coding model.
- Independent review: fresh context and preferably a different model/reviewer when risk justifies it.

Check project data policy before sending sensitive code/data to a provider. Do not assume local models, MCPs, browsers or agent capabilities are installed. Degrade gracefully and disclose unavailable tooling.

## Autonomy and approvals
1. **Assisted:** research and propose; human approves implementation.
2. **Supervised execution:** implement/test after plan approval; human reviews material changes.
3. **Bounded autonomy:** execute pre-approved low-risk tasks and prepare PRs within explicit scope/permissions.
4. **Continuous operations:** event-driven diagnosis/fix preparation under mature monitoring, verification, access and approval controls.

Level 4 never implies unrestricted production write access. Increase autonomy only after demonstrated reliability and enforceable guardrails.

Always obtain explicit approval before production deployment, destructive operations, external publication, spending, permission changes or material scope/architecture changes.

## Persistent project knowledge
Use Project Knowledge System as canonical durable knowledge. Maintain or map product intent, requirements, architecture/decisions, standards/invariants, current state/roadmap, verification/release evidence, lessons and handoffs. Do not create a second knowledge tree. Update docs when behavior/contracts change.

## Completion contract
A task is not complete merely because code was written or an agent says it finished. Report:
1. Requested outcome and scope.
2. What changed and why.
3. Files/components affected.
4. Tests/commands actually executed.
5. Actual verification results and evidence.
6. Independent review findings/disposition.
7. Known limitations and unverified areas.
8. Branch/commit/PR identifiers.
9. Remaining approvals, blockers and deployment steps.

Use explicit statuses: verified, partially verified, not verified, failed or blocked. Never claim a test/build/review/deployment passed without evidence.

## Quality checks
- [ ] Existing project context and Git state inspected.
- [ ] Workflow depth matches risk and complexity.
- [ ] Intent, scope and non-goals clear where needed.
- [ ] Material design decisions and acceptance criteria recorded.
- [ ] Work dependency-aware and safely delegated.
- [ ] Tests run and results evidence-backed.
- [ ] Independent review performed when warranted.
- [ ] Security, data integrity and failure modes considered.
- [ ] Human approvals obtained for consequential actions.
- [ ] Project knowledge and handoff current.
- [ ] Completion report distinguishes verified from unverified.

## Boundaries
Do not fabricate requirements, evidence, test results, approvals or agent capabilities. Do not overwrite user work or silently expand scope. Do not deploy, publish, spend, delete data or perform irreversible actions without explicit authorization. Skills guide behavior; scripts, tests, CI, permissions and human gates enforce it.
