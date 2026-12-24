# Shared Clean Architecture principles

Apply these principles in context, not as a requirement for specific directory names, four packages, or an interface for every dependency. Classify code by its responsibility and actual dependencies.

- **Domain:** business entities, value objects, invariants, and behavior. It must not depend on application, infrastructure, presentation, or framework details. Domain-owned abstractions are appropriate when needed to express domain concepts.
- **Application:** use cases, orchestration, workflows, and ports they need. It may depend on the domain and inward-owned contracts, but not outward implementations or delivery and persistence frameworks. Keep transport and persistence models out of its contracts.
- **Infrastructure:** persistence, messaging, external-service, and other technical adapters. These implement inward-owned ports and translate external data and protocols at the boundary.
- **Presentation:** UI and delivery adapters such as controllers and handlers. These translate input and output; business decisions belong in the domain or application.

Source-code dependencies point inward. The inner consumer owns an abstraction suited to its needs; an interface beside an infrastructure implementation does not by itself invert a dependency. Runtime control and data can flow outward through ports. Composition roots are outermost wiring and may reference concrete implementations and inner interfaces; wiring must not leak into policy code.

Trace actual imports, types, annotations, generated code, framework coupling, and service location where relevant. Check port ownership, implementations and wiring, boundary model and error translation, and policy misplaced in outer layers. Distinguish source dependencies from runtime calls.

A documented or intentional violation is still a violation. Report any evidenced rationale and tradeoff separately without inventing intent. Distinguish confirmed violations, risks, and unanswered questions; provide file and line evidence and scope limitations. An incomplete investigation cannot establish project-wide compliance.

Prefer existing suitable capabilities and the smallest correction that improves the relevant boundary. Do not introduce speculative layers, interfaces, duplicate services, or mechanical moves. Preserve behavior and public contracts unless a change is authorized or necessary and explained. Validate behavior and dependency direction with appropriate existing tools; recommend automated boundary checks when useful. Instructions are not an enforcement mechanism.

Investigate ambiguity using available evidence. If consequential intent, behavior, scope, design, compatibility, or acceptance criteria remain unclear, ask the human and pause affected work rather than deciding by assumption. Preserve the original objective and confirmed decisions when updating a plan. Report unavailable evidence and checks explicitly.
