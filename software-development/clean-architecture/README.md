# Clean Architecture

A GitHub Copilot CLI plugin providing the `clean-architecture` agent. It assesses domain, application, infrastructure, and presentation responsibilities, checks inward source dependencies and dependency inversion, and recommends evidence-backed remediation. It can also guide requested code changes.

## Install and use

From the repository root in PowerShell:

```powershell
copilot plugin install .\plugins\clean-architecture
```

Local-path installation is deprecated by Copilot CLI and may be unavailable under a marketplace allowlist. See GitHub's [plugin creation guide](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/plugins-creating) for installation and marketplace options. Reinstall after changing a locally installed plugin because the CLI caches it.

Start a Copilot CLI session in the project to assess, select `clean-architecture` using `/agent`, and request a review or a specific implementation task. For example:

> Review this project for Clean Architecture violations, with evidence and incremental remediation suggestions.

The agent is an opt-in, instruction-based reviewer, not an automatic or infallible enforcement mechanism. Installing it alone does not inspect or block changes. Use project-specific architecture tests and CI checks to enforce dependency boundaries, and review the agent's findings and limitations.
