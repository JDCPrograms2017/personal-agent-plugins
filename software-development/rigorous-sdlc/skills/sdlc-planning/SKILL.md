---
name: sdlc-planning
description: Discover, design, and divide a human-defined software feature into reviewable, testable SDLC phases and potential stacked pull requests.
---

# Phased feature planning

Use for feature discovery, design, test planning, or phase and PR-stack planning. A plan-only request does not authorize implementation, branches, PR creation, merging, or deployment.

1. Clarify the requested outcome, users, scope, constraints, existing behavior, and observable success criteria. Inspect relevant code, dependencies, configuration, tests and documentation; distinguish facts from assumptions. Ask about decisions that materially affect behavior, design, scope or risk.
2. Trace the relevant paths and interfaces. Consider alternatives with concrete tradeoffs; use existing conventions and avoid speculative abstractions. Assess applicable security, privacy, accessibility, performance, resilience, compatibility, data integrity and operational risks. Identify baseline failures, unknowns, and external dependencies.
3. Turn requirements into observable acceptance criteria, including negative paths, boundaries, and regressions. Map them to test levels and scenarios, fixtures or contract tests, plus build, integration and runnable-state checks appropriate to the project. State what cannot be checked and why. Do not promise exhaustive coverage or rely on a percentage as proof of correctness.
4. Decompose the work into the smallest *cohesive* reviewable changes that collectively deliver the feature. Use a dependency graph, not an arbitrary number of phases. For each phase state:
   - Purpose, behavior delivered, exclusions, prerequisites, and intended parent/base.
   - Design and affected boundaries, including interfaces, data changes, compatibility and any temporary flag or bridge. Describe the runnable state and how existing functionality remains usable.
   - Acceptance criteria, targeted tests and executable verification commands when known; otherwise identify how to discover them. Include failure cases and relevant prior-phase regression checks.
   - Reviewer focus, expected change size or risk, rollback or migration considerations, and exit gate. Describe any follow-up needed to remove temporary scaffolding.
5. Check every phase can be built and exercised against its intended base to the extent the project allows, with no broken default path. For a dependent stack, each potential PR targets its immediate predecessor; the first targets the agreed integration base. Distinguish intended from actual bases. If no safe boundary exists, propose alternatives and ask the human before proceeding.
6. Summarize feature-wide coverage across the phases, including end-to-end integration, release/rollout, monitoring and rollback as applicable. Make the final feature outcome and remaining risks explicit. Present decisions requiring approval, and update the phase ledger when the human changes scope or feedback changes assumptions.

Use a conversation ledger unless the user asks for an artifact or project conventions require one. Record actual evidence and revisions only after they exist. A plan is not evidence that checks passed, and a stack plan alone does not authorize publishing one.
