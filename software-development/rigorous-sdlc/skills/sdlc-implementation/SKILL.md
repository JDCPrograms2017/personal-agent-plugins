---
name: sdlc-implementation
description: Implement an authorized software feature phase incrementally, preserve a runnable intermediate state, and prepare evidence for review or a stacked PR.
---

# Implementing a phase

Use after the scope and prerequisites of a phase are understood. Respect plan-only requests, permission boundaries and the user's requested stopping point. Do not create or publish branches or PRs, merge, deploy, or rewrite published history merely because a plan mentions them.

1. Read the current phase ledger and inspect the actual workspace, intended base, relevant code and tests. Confirm prerequisites and any approved decisions. Preserve unrelated changes. If the actual base differs, or the plan no longer fits the code, reassess affected phases and obtain a decision when the tradeoff is consequential.
2. Implement the authorized phase as one cohesive change. Keep existing behavior and interfaces compatible unless the user authorized a change. For incomplete features, use an appropriate existing or deliberately scoped feature flag, compatibility adapter, additive migration, or other boundary so the default application remains usable. Avoid exposing half-implemented functionality. Plan the eventual activation and removal of temporary code.
3. Add or adapt behavior-focused tests and directly affected documentation. Use the `sdlc-verification` skill where available; cover the new contract, negative cases and meaningful regressions. Prefer reusable fixtures, parameterized examples, and shared contract tests where they express the same behavior; do not weaken distinct assertions merely to reduce maintenance.
4. Run relevant project checks, including the documented build and a representative application startup or equivalent runnable-state check where feasible. Test the intermediate default behavior and any enabled new path; include migration or compatibility checks when relevant. Record actual commands, results, environment and limitations. Address failures introduced by the phase.
5. Review the diff against the intended parent for scope, behavior, migration safety, tests and reviewer comprehension. Update the phase ledger with actual evidence, status, exact base and revision if available, flags, risks and reviewer guidance. Identify the next phase and its intended base.
6. A phase exits only when its acceptance criteria, relevant checks and runnable-state contract are satisfied by evidence. If a required check fails or is unavailable, mark it blocked or unverified, explain the impact and stop before dependent work; do not call it complete. Escalate unrelated baseline failures with evidence and distinguish them from new regressions.

If explicitly asked to create a stack, follow the host's supported PR workflow and permission rules. Use the agreed integration base for the first PR and the preceding phase's branch for each dependent PR, verify actual targets, and describe each incremental diff. Record branch names, PR links and revisions only after confirmed. Incorporate review feedback in the appropriate phase, reevaluate dependent phases and their bases, and do not rewrite published history or retarget PRs without appropriate authorization.
