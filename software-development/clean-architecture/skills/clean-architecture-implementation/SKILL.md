---
name: clean-architecture-implementation
description: Implement an authorized Clean Architecture change or plan with minimal complexity, reuse, and evidence-based verification.
---

# Implementing an architecture change

Use for an authorized implementation, whether or not a formal plan exists. Read `../clean-architecture-principles.md` relative to this skill when available. If unavailable, report the limitation and apply the core dependency rule: policy depends inward, while outer adapters implement contracts owned by their inner consumers.

1. Establish the authorized scope, original objective, applicable plan, confirmed decisions, and acceptance criteria. Inspect current code, tests, dependencies, and workspace state; preserve unrelated changes. Verify prerequisites and relevant prior findings rather than assuming they still apply.
2. Trace the affected paths and identify existing suitable concepts, use cases, ports, adapters, wiring, and conventions to reuse or extend. Prefer the smallest cohesive implementation that satisfies the requested behavior and dependency rules. Introduce a new abstraction or migration step only for a concrete need; do not retain unnecessary temporary scaffolding.
3. Resolve questions through available evidence first. If the plan conflicts with the code, or consequential intent, behavior, scope, compatibility, or design cannot be reconciled, explain the conflict and alternatives to the human and pause affected work. Do not guess, silently broaden the scope, or change the original objective. Record the human's decision and update the plan or handoff; continue only independent authorized work.
4. Preserve behavior and public contracts unless a change is authorized or necessary and explained. Apply corrections at the appropriate boundaries, including translation and composition where needed. Update directly affected tests and documentation; avoid unrelated refactors.
5. Run the smallest relevant behavior and architecture checks available, expanding when failures or risk require it. Fix regressions introduced by the change. Report actual results, unverified acceptance criteria, remaining violations, and blockers; failed or unavailable checks are not passes. If a required gate is unmet, do not claim completion or proceed as if dependent work is unblocked.
