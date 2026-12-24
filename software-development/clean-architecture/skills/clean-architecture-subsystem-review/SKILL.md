---
name: clean-architecture-subsystem-review
description: Review a specifically identified subsystem and its immediate Clean Architecture boundaries without expanding to an unrelated whole-codebase audit.
---

# Scoped subsystem review

Use when the human identifies a subsystem, feature, or bounded code path for architectural review. Read `../clean-architecture-principles.md` relative to this skill when available. If unavailable, report the limitation and apply the core dependency rule: policy depends inward, while outer adapters implement contracts owned by their inner consumers.

1. Identify the requested subsystem, review goal, entry points, and boundaries from the request and available evidence. If the identity, boundaries, or intended outcome remain consequentially ambiguous, ask the human and pause affected work rather than choosing a scope by assumption.
2. Inspect relevant code, tests, documentation, configuration, and dependency declarations. Trace representative paths across the subsystem's immediate boundaries, including port ownership, implementations, composition, models, and source dependency direction. Look for existing compliant capabilities and conventions that changes should preserve.
3. Keep investigation bounded. Follow dependencies outside the initial scope when needed to substantiate a finding or understand an affected boundary; explain the expansion. If evidence suggests a substantially broader review or change, report it and seek authorization rather than silently broadening the task.
4. Lead with confirmed findings ordered by impact, each with file and line evidence, violated rule, consequence, and feasible correction. Separate risks and unknowns from confirmed violations. Summarize the inspected scope, compliant boundaries worth preserving, unverified areas, and checks performed. A finding-free scoped review is not proof of wider compliance. Do not modify code merely because a review was requested.
