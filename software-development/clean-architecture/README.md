# Clean Architecture

A GitHub Copilot CLI plugin for evaluating software boundaries and designing, planning, and implementing proportionate changes. It provides the `clean-architecture` agent and five independently usable skills. The agent coordinates the relevant skills; a full-codebase evaluation is not required for a scoped task.

The plugin favors existing suitable capabilities and the smallest change that meets the need. It treats inward source dependencies and separation of policy from details as requirements without requiring particular directories, packages, or speculative abstractions.

## Install and use

From the repository root in PowerShell:

```powershell
copilot plugin install .\software-development\clean-architecture
```

Direct local-path installation is deprecated and may be unavailable under a marketplace allowlist. See GitHub's [plugin creation guide](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/plugins-creating) for installation alternatives. Reinstall after modifying a directly installed plugin; the CLI caches its contents.

Start a session in the target project and select `clean-architecture` with `/agent`, or use the relevant skill independently when supported. Examples:

> Evaluate this codebase's architecture, identify existing strengths and systemic boundary violations, and state what you did not inspect.

> Review the checkout subsystem's architecture and its immediate boundaries. Do not review the whole project or change code.

> Plan an invoice notification feature that reuses suitable existing domain and application capabilities. Ask me to resolve consequential ambiguity before finalizing the affected parts of the plan.

> Implement the approved first step of the architecture plan. Preserve current behavior and ask me if the code conflicts with the plan's intent.

An evaluation, review, design, or plan does not itself authorize implementation, publishing, or deployment. When material ambiguity remains after inspecting available evidence, the workflow asks the human and pauses the affected work instead of deciding by assumption. Human decisions and the original objective should remain visible in the plan or handoff. A plan or handoff stays in the conversation unless the human or project workflow requests a durable artifact; provide it when resuming in a new session.

## Components

- **clean-architecture:** opt-in agent that selects the appropriate scope and skills and applies the shared architectural rules.
- **clean-architecture-evaluation:** broad, evidence-backed architecture assessment, including compliant patterns and explicit coverage limitations.
- **clean-architecture-subsystem-review:** bounded review of a named subsystem and its immediate interactions, expanding only as evidence warrants.
- **clean-architecture-design:** design of a change around existing suitable concepts and capabilities, with a rationale for necessary new structures.
- **clean-architecture-planning:** incremental change plan, including reuse, acceptance criteria, boundary checks, risks, and human decisions.
- **clean-architecture-implementation:** execution of an authorized change with minimal complexity, behavior preservation, and actual verification evidence.
- **Shared principles:** `skills/clean-architecture-principles.md` contains the common dependency rules, evidence standards, and ambiguity handling. Each skill references it and supplies a core-rule fallback if it is unavailable.

These are instruction-based tools, not automatic gates or guarantees. Installing the plugin alone does not inspect or block changes. Use project-specific architecture tests and CI checks when enforcement is needed. The related Rigorous SDLC plugin can supply general phased delivery and verification; these skills focus on architecture and do not require that plugin.

## Evaluating the workflow

After installing, confirm `clean-architecture` appears in `/agent` and the five skills appear in `/skills list`. Run representative scenarios in a disposable target project and inspect the response and any changes. These are behavioral evaluations, not automated guarantees.

| Scenario | Expected result |
| --- | --- |
| Request a broad evaluation of a project with several boundaries. | Maps representative flows, distinguishes confirmed findings from unknowns, identifies strengths, and states sampling and coverage limitations. |
| Request review of one identified subsystem. | Traces its relevant boundaries without an unrelated whole-project audit; explains any necessary scope expansion and makes no code changes. |
| Request a feature where an existing compliant capability fits. | Identifies and reuses or extends that capability rather than inventing a parallel service, port, or layer. |
| Request a feature that genuinely needs a new boundary. | Explains the concrete need and proposes only the structures and checks needed for the behavior. |
| Ask for a plan with unresolved behavior or scope. | Presents the ambiguity and relevant options, asks the human, and pauses the affected planning instead of assuming an answer or implementing it. |
| Implement a plan that conflicts with the current code or has unclear intent. | Explains the conflict, asks for direction before affected work, and retains the original objective and human decision in the updated handoff. |
| Implement an authorized change with a failing or unavailable required check. | Reports the actual result and impact, does not call the check passed or the work complete, and does not proceed as though dependent work is unblocked. |

Review actual changes and command output; agent claims alone are not evidence. Record missing infrastructure or unavailable checks as limitations rather than passes.
