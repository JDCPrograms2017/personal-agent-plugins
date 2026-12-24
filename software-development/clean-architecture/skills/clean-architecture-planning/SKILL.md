---
name: clean-architecture-planning
description: Plan incremental Clean Architecture changes or new capabilities using existing code, evidence, and human decisions without implementing them.
---

# Architecture change planning

Use for a plan to correct architecture, add functionality, or evolve a boundary. A plan-only request does not authorize implementation, branches, pull requests, or deployment. Read `../clean-architecture-principles.md` relative to this skill when available. If unavailable, report the limitation and apply the core dependency rule: policy depends inward, while outer adapters implement contracts owned by their inner consumers.

1. Establish the original objective, desired behavior, scope, constraints, and acceptance criteria. Inspect relevant existing code, dependencies, tests, and documentation; use previous evaluations or reviews as leads and verify assumptions that matter to the plan. A full-codebase evaluation is not a prerequisite.
2. Identify existing suitable domain concepts, use cases, ports, adapters, wiring, and conventions to reuse or extend. Compare proportionate options and describe why any proposed new structure is needed. Avoid reproducing an existing capability or prescribing a port, layer, or migration step without a concrete reason.
3. If consequential intent, behavior, scope, dependency choices, compatibility, or acceptance criteria cannot be reconciled from evidence, present the ambiguity and relevant options to the human and pause the affected planning. Record confirmed decisions and unresolved questions; do not substitute assumptions for decisions. Retain the original objective when incorporating feedback.
4. Produce the smallest cohesive sequence of changes suited to the risk. For each step identify purpose, affected responsibilities and dependencies, reuse, exclusions, prerequisites, behavior and public-contract preservation, acceptance criteria, focused behavioral and boundary checks, migration or rollback considerations where relevant, and remaining unknowns. Describe how intermediate states remain usable when work is phased.
5. Identify implementation risks, deferred findings, and decisions requiring approval. Treat planned checks as proposed, not passed. Keep the plan and handoff in conversation unless the human or project workflow requests a durable artifact. Seek authorization before implementation when a plan or approval was requested; do not infer authorization for broader changes.
