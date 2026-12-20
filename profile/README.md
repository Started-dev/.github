<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/profile-banner-ink.png">
  <source media="(prefers-color-scheme: light)" srcset="./assets/profile-banner-paper.png">
  <img alt="Started — Relay emblem, wordmark and tagline: Software engineering, independently." src="./assets/profile-banner-paper.png" width="100%">
</picture>

# Your models. Your tools. Your source code.

Started is a local-first coding agent being prepared for open-source release. Work in the development environment you already use, connect a supported model, and stay in control of the changes.

[Website](https://started.dev) · [Public repositories](https://github.com/orgs/Started-dev/repositories) · [Runner](https://github.com/Started-dev/runner)

## Independent by construction

- **Bring your own model.** Connect supported hosted providers, OpenAI-compatible endpoints or local inference without a mandatory gateway.
- **Work where your code lives.** Use the desktop app or terminal interface to explore, edit and verify changes across your workspace.
- **Stay in control.** Review changes and command approvals; recover from checkpoints rather than relying on a black box.

## The project

Started is built as independent, composable components. Clients share the same core agent instead of reinventing its behavior.

| Component | Responsibility |
| :--- | :--- |
| Agent | Task execution, tools, context and change review |
| Desktop | A dedicated workspace and interactive agent experience |
| CLI & TUI | Terminal-native execution and interactive sessions |
| Model adapters | Provider connections and model discovery |
| SDK | Shared contracts and client integration |
| MCP | Extensible tools and server integration |
| Runner | Execution infrastructure |
| Cloud | Optional hosted workflows |

## Release status

Development is at the 1.0 release-candidate stage. The public source rollout and signed desktop distributions are pending release verification. Public components are listed under the organization's repositories as they become available.

---

Built for developers who want ownership of their development environment.
