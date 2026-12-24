---
name: clean-architecture-evaluation
description: Evaluate a codebase's overall Clean Architecture boundaries, existing strengths, and systemic risks using evidence.
---

# Codebase architecture evaluation

Use for a broad architecture assessment, not a review of only a named subsystem. Read `../clean-architecture-principles.md` relative to this skill when available. If unavailable, report the limitation and apply the core dependency rule: policy depends inward, while outer adapters implement contracts owned by their inner consumers.

1. Establish the assessment's purpose, repository or project scope, and constraints. Resolve ambiguity through inspection; ask the human and pause affected work if the intended scope or outcome remains consequentially unclear. Do not assume an assessment authorizes changes.
2. Inspect architecture documentation, project structure, dependency declarations, configuration, and tests. Identify major responsibilities, existing useful capabilities, composition roots, and likely boundary crossings. Select representative flows and trace actual source dependencies, ports, adapters, models, and wiring; expand when evidence warrants it.
3. Distinguish systemic patterns from isolated examples. For each confirmed violation, identify the files and lines, dependency direction and rule, practical impact, and proportionate remediation. Report any documented rationale separately. Identify useful compliant boundaries and capabilities to preserve.
4. Present a concise architecture map and prioritize findings by impact. State what was inspected or sampled, what was not verified, and any uncertainty or checks performed. Do not extrapolate samples into a claim of full coverage or project-wide compliance. Recommend further scoped review or incremental planning only where useful; do not make changes without authorization.
