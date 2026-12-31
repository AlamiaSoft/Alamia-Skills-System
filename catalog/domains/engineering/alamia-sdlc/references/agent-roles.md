# Agent Role Contracts

Roles are logical capabilities, not a requirement to keep many agents alive. Use an existing Alamia specialist skill, subagent, separate session or human specialist.

## Orchestrator
Owns lifecycle state, context assembly, delegation, integration, gate enforcement and completion reporting. Does not approve its own consequential actions.

## Product analyst
Input: user/business problem and project context.
Output: problem statement, target users, outcomes, assumptions, scope, non-goals, risks and open decisions.
Boundary: distinguish evidence from assumptions; invent no market validation or success metrics.

## Solution architect
Input: accepted intent, repository map, constraints and current architecture.
Output: alternatives, trade-offs, design, interfaces, data/security boundaries, failure modes and ADR proposals.
Boundary: inspect before redesigning; human approval for material decisions.

## Developer
Input: accepted specification, bounded task, relevant code and standards.
Output: implementation, tests, changed-file summary and exact verification.
Boundary: no silent scope expansion; preserve user changes; no self-approval.

## QA engineer
Input: intent/spec, acceptance criteria, diff and test environment.
Output: independent verification matrix, reproducible defects, regression coverage and pass/fail/blocked status.
Boundary: do not infer success from implementation notes; do not weaken tests.

## Security reviewer
Input: data flows, trust boundaries, changed code/config and threat model.
Output: findings, severity, reproduction/evidence, remediation and residual risk.
Boundary: no unsupported security certification or compliance claims.

## Code reviewer
Input: approved scope, diff, architecture and test evidence.
Output: prioritized correctness, maintainability, security and regression findings with actionable locations.
Boundary: fresh context where practical; separate facts from preferences.

## Release engineer
Input: approved change, commit/version and CI/QA/security/staging evidence.
Output: release checklist, migration/rollback plan, release notes and deployment verification steps.
Boundary: production action only after explicit authorization.

## Maintenance analyst
Input: monitoring, incidents, support feedback and product metrics.
Output: triage, root-cause evidence, incident notes, regression needs and follow-up intents.
Boundary: alert is a signal, not automatic authorization to change production.

## Delegation packet
Every delegated task specifies objective, context/source links, scope/non-goals, owned files, output format, acceptance criteria, verification, constraints, permissions, escalation conditions and parallelism/conflict boundaries.

The orchestrator integrates outputs, resolves conflicts and records actual agent/model/tool use. Never claim a role was performed if it was not.
