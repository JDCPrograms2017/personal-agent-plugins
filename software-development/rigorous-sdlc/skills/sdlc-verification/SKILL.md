---
name: sdlc-verification
description: Design maintainable feature tests, verify phase gates, and review release and operational readiness using evidence.
---

# Verification and review

Use for a feature test strategy, phase verification, review feedback, or release readiness. Scope checks to the change and its risks, then expand when evidence requires it. Follow the project's tooling and policies.

## Test design

- Map each acceptance criterion and affected contract to observable tests and appropriate levels: focused unit or component checks, integration and end-to-end checks where warranted, plus regression checks for existing behavior. Include boundary values, invalid input, failures, retries or concurrency where relevant, and applicable security, privacy, accessibility, performance and compatibility cases.
- Express tests in terms of public behavior and invariants rather than internal call sequences or incidental formatting. Reuse existing builders and fixtures; use parameterized cases, shared contract suites or property-based tests when they make distinct behavior easier to extend. Keep scenarios readable and independent, assert meaningful outcomes and avoid copying production logic into the oracle. Do not change unrelated tests merely to reach a coverage number.
- Consider supported implementations, old and new clients, migration states, and feature-flag on/off states where applicable. Cover the integration of phases as well as each phase's intermediate behavior. A coverage metric can reveal gaps but does not establish full behavioral coverage. Explicitly identify untested risks and infeasible cases.

## Evidence and gate

- Discover actual project commands and prerequisites; do not invent commands or results. Run the smallest meaningful checks, expanding for risk or failures. Include a build and representative startup, smoke test, or equivalent runnable-state check where feasible; verify default and enabled paths where relevant.
- For each acceptance criterion, distinguish passed, failed, and not verified, and record the evidence or reason. Note command, result, relevant environment, baseline failures and whether failures were introduced by the phase. Repair new regressions. A failed, skipped or unavailable required check is not a pass and blocks the phase gate and dependent phases.
- Review the actual incremental diff against the intended base. Focus on correctness, data integrity, compatibility, security, failure handling, maintainability, observability, and test gaps appropriate to the change. Report concrete findings and evidence, separating confirmed defects from hypotheses. Incorporate feedback and reverify impacted behavior; reassess later phase assumptions.

## Release and operations

When applicable, assess rollout prerequisites, configuration and flag defaults, migration ordering and reversibility, monitoring and alerting, ownership, rollback and cleanup. Validate against the actual deployment environment only when authorized and available. Report what was checked, what remains unverified, and who or what must act next. Do not represent a proposed rollout, local test, or review as a completed release.
