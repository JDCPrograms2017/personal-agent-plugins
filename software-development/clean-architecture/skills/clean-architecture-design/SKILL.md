---
name: clean-architecture-design
description: Design a new or changed capability around existing compliant code and Clean Architecture boundaries while avoiding unnecessary abstractions.
---

# Design for reuse and clear boundaries

Use to design a proposed capability or change, including as input to planning or implementation. Read `../clean-architecture-principles.md` relative to this skill when available. If unavailable, report the limitation and apply the core dependency rule: policy depends inward, while outer adapters implement contracts owned by their inner consumers.

1. Establish the requested behavior, constraints, affected scope, and existing contracts. Inspect the relevant flows, code, tests, and composition before proposing a design. Where available, use prior findings as leads, not proof that the current code still matches them.
2. Inventory existing domain concepts, use cases, ports, adapters, wiring, and other capabilities relevant to the change. Identify their responsibilities, boundaries, suitability for reuse or extension, and any confirmed violations that reuse would perpetuate. Cite evidence and distinguish unknowns from verified facts.
3. Compare reuse, extension, and new construction as appropriate. Choose the simplest option that meets the requested behavior while respecting relevant boundaries. Explain any necessary new abstraction or duplication in terms of a concrete need; do not add layers or interfaces for symmetry, future possibilities, or naming alone.
4. Describe the affected responsibilities, dependency directions, data and error translation, composition, behavior, and relevant tests. State what stays unchanged and note risks or unknowns. If a design choice or original intent cannot be resolved from evidence and could materially affect behavior, scope, compatibility, or architecture, present the alternatives to the human and pause the affected design until clarified.
5. Provide a concise reuse inventory and decision rationale for the planning or implementation handoff. A design is not permission to implement or broaden the request.
