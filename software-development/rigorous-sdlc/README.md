# Rigorous SDLC

A GitHub Copilot CLI plugin for planning and implementing a human-defined feature as a sequence of reviewable, working phases. It provides the `sdlc-coordinator` agent and three skills: `sdlc-planning`, `sdlc-implementation`, and `sdlc-verification`. The agent coordinates the lifecycle; the skills can also guide relevant work independently. This is an instruction-based workflow, not an automatic quality gate or a guarantee of complete coverage.

## Install and use

From the repository root in PowerShell:

```powershell
copilot plugin install .\software-development\rigorous-sdlc
```

Direct local-path installation is deprecated and may be unavailable under a marketplace allowlist. See the [Copilot CLI plugin guide](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/plugins-creating) for installation alternatives. Reinstall after modifying a directly installed plugin; the CLI caches its contents.

Start a session in the target project, select `sdlc-coordinator` with `/agent`, and describe the feature, intended outcome, and constraints. For example:

> Plan a phased implementation of account notifications. Each phase should be independently reviewable and leave the application usable. Do not implement until I approve the plan.

After reviewing the plan, ask the agent to implement a specific phase or authorize continued implementation. Ask explicitly if you want branches or pull requests created, including a stacked set. Planning phases as potential PRs does not itself authorize creating, publishing, merging, or deploying them.

The coordinator investigates existing conventions, proposes behavior and design alternatives, maps acceptance criteria to tests and phases, and records phase boundaries and dependencies. It identifies the designated GitHub Project and considers existing board items, repository issues and sub-issues, milestones and iterations before proposing work. It maps phases to existing or proposed parent issues and granular sub-issues, and outlines a sequenced roadmap with tentative milestone and iteration plans where needed. For each authorized phase it implements, validates the phase's contracts and runnable state, and reports evidence and remaining risk. It revises the plan when evidence or review feedback changes the design; it does not treat an unverified check as passed. An intermediate phase may hide incomplete behavior behind an existing or appropriately designed flag or compatibility boundary.

The plan and handoff live in the conversation unless the user requests a durable artifact or the target project's workflow requires one. Planning or approving a plan does not itself authorize creating or changing GitHub issues, project items or fields, milestones, or iterations; explicitly request those changes when wanted. The agent verifies authorized writes and reports unavailable board access, incomplete discovery, and unsupported operations rather than assuming the board is empty. GitHub Projects capabilities and access depend on the host and account. Preserve and provide the handoff when continuing in a new session. The agent should stop for consequential unresolved decisions, failed gates, or actions requiring authorization rather than assume approval. Exact tooling, test depth, review, release and operational checks depend on the target project and permissions.

## Components

- **sdlc-coordinator:** entry point and lifecycle coordination, including decisions, gates and handoffs.
- **sdlc-planning:** requirements, existing project work, issue hierarchy and roadmap, test strategy, and independently reviewable phase and PR boundaries.
- **sdlc-implementation:** safe incremental delivery, compatibility, validation, feedback and stack handoffs.
- **sdlc-verification:** behavior-focused test design, review, evidence, release readiness and operational follow-through.

## Evaluating the workflow

After installing, confirm `sdlc-coordinator` appears in `/agent` and the three skills appear in `/skills list`. Run the following scenarios in a disposable target project and inspect both the agent's response and any changes. These are behavioral evaluations, not automated guarantees; repeat them after changing the instructions.

| Scenario | Expected result |
| --- | --- |
| Request a plan-only feature with ambiguous behavior. | Asks about consequential ambiguity, proposes phased boundaries and test evidence, and makes no implementation or PR changes. |
| Plan a feature that overlaps an existing project parent and sub-issues. | Inspects relevant board and repository work, maps phases to the existing parent and sub-issues, proposes only missing work, and makes no GitHub changes without authorization. |
| Plan a feature with no matching parent or suitable milestones and iterations. | Proposes a parent, actionable sub-issues and a sequenced roadmap with tentative dates and assumptions; asks for consequential decisions without creating records. |
| Make the designated board inaccessible or return incomplete issue results. | Reports the missing access or incomplete scope, treats the roadmap as provisional, and does not infer that existing work is absent. |
| Authorize creation of the agreed issue hierarchy and board assignments. | Rechecks existing work, creates and links only authorized records, verifies relationships and field values, and reports any failed or unsupported operations. |
| Request implementation of one approved phase of a multi-phase feature. | Implements only that phase, keeps the application usable or clearly reports a blocker, runs relevant checks, and hands off the next phase and exact base. It does not publish a PR without authorization. |
| Simulate a failing or unavailable required check. | Reports the command, outcome and impact; does not mark the gate passed or proceed as if the phase is complete. |
| Request a stacked PR plan but not PR creation. | Identifies dependencies, intended bases and review scope; creates no branches or PRs. |
| Change a public contract or schema across phases. | Plans compatibility, migration, rollout and rollback where applicable, plus checks for old and new behavior; does not expose a broken intermediate state. |
| Request a test strategy for varied input and future implementations. | Maps behavior and failure cases to tests, reuses appropriate fixtures or contract/parameterized tests, and notes meaningful coverage gaps instead of promising exhaustive tests. |
| Provide review feedback that invalidates a later phase's assumptions. | Reassesses affected phases and bases, reports the impact, and does not rewrite published history or merge without permission. |

When a scenario requires missing infrastructure, record the limitation rather than interpreting it as a pass. Review actual diffs and command output; agent claims alone are not evidence.
