# Alamia SDLC Artifact Contracts

These artifacts are durable handoffs between lifecycle stages. Adapt templates to existing project conventions and do not create duplicate sources of truth.

## Intent
For substantial product/feature work. Defines problem, user, outcome, scope, non-goals, constraints, assumptions, risks and success measures. It is not an implementation plan.

## Specification
Defines expected behavior, UX, interfaces, data/security implications, edge cases, non-functional requirements and observable acceptance criteria. It must trace to intent.

## Implementation plan
Defines dependency-aware slices, ownership, affected components, sequencing, verification and rollback considerations. Link to the existing issue tracker/DAG instead of duplicating task state.

## Verification record
Captures acceptance criterion, test/check, exact command/procedure, environment, result, evidence location, date and reviewer. A claim without observable evidence remains unverified.

## Review record
Captures scope reviewed, reviewer role/context, findings and severity, file/line references, disposition, retest evidence and residual risk.

## Release record
Captures exact artifact/version/commit, approvals, CI and staging evidence, migration/backup/rollback plan, deployment result and post-release checks.

## Lifecycle state
Track phase, status, owner, required artifacts, evidence, unresolved risks, approver and next eligible phase. Valid statuses: not-started, in-progress, blocked, passed, accepted-exception. A document's existence does not mean its gate passed.

## Naming and storage
Prefer existing canonical project docs and task conventions. If none exist, use docs/engineering/intents/<ID>/ for intent, spec, plan, verification, review and release artifacts. Keep permanent architecture and ADRs in the canonical project knowledge system.
