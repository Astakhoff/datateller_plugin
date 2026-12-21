# DataTeller plugin

Package version: **0.2.10**.

DataTeller connects your data catalog, metrics, reports, access, Google Tag Manager
and monitoring for BigQuery, ClickHouse and AWS analytics through one MCP entry at
`https://app.datateller.ai/mcp`.

| Surface | Connection and methodology |
|---|---|
| Claude Code / Codex desktop | Local public package and OAuth; `claude` / `codex` section |
| Cowork | Install from the marketplace in Cowork and connect through OAuth. See `claude`. |
| Claude Desktop Chat | Use the `claude` section. Local hooks do not run in Chat. |
| Claude.ai, desktop or mobile browser | Remote MCP and OAuth; `claude` section, without local hooks |
| ChatGPT, desktop or mobile browser | Custom MCP through ChatGPT's interface and OAuth; `chatgpt` section |

Availability depends on client capabilities and account policy. After connection, the
single `datateller_plugin_setup_guide` provides current steps and readiness boundaries.
Advertised UI support does not prove form display; verify each surface separately.

## Local package setup

For a first install, open the [GitHub installation guide](https://github.com/Astakhoff/datateller_plugin).
It includes a request you can paste into Codex desktop or Claude Code before the
skill is available. Add the repository as a plugin source if needed, then install
`datateller@datateller` from that source. If already installed, check that it is enabled.
In claude.ai, Claude Desktop Chat or Cowork, add the same repository through
**Customize > Plugins > Add > Add marketplace**; the plugin is saved to your account,
so do not install it again in Claude Code signed in to that account.

Choose **Connect** if offered on the installed plugin card or use the client's own
sign-in action. Complete OAuth personally and select projects. In a new chat, use
**Setup** or ask Codex to run `dt-setup`. In Claude Code, select
`/datateller:dt-setup` when available. Continue an active setup from the next
unverified step. The skill reads `datateller_plugin_setup_guide` on this connection,
first `common`, then only the selected `claude`, `codex` or `chatgpt` section.

The methodology is maintained in DataTeller Agent Skills -> core -> plugin_setup.
It distinguishes clients, capabilities and verified readiness. It is unavailable before
OAuth; installation and connection alone do not prove that ratings work.

## Hook requirements

- Claude Code **2.1.308** or later, including the Code tab in Claude Desktop.
- Codex **0.163.0-alpha.11** or later; this version ships with Codex desktop **26.1016**.

Client version is only a prerequisite. Verify form support and personal hook trust using
the current server methodology. A newer version alone does not establish rating readiness.

For rating and data-recording documentation, ask the assistant to read `plugin.feedback-hooks`
in DataTeller Help on the shared connection.

## Direct MCP connection

Shared entry: `https://app.datateller.ai/mcp`. Access controls are the same; local plugin
hooks are absent. The authorized `datateller_plugin_setup_guide` supplies setup details
and does not promise another client's capabilities to an unknown client.

## Contents

| Component | Purpose |
|---|---|
| `.claude-plugin/plugin.json` | Claude metadata |
| `.codex-plugin/plugin.json` | Codex metadata, hooks and onboardingSkill |
| `.mcp.json` | One shared DataTeller MCP entry |
| `skills/` | Seven local connection checks and pointers to server methodologies |
| `hooks/` | DataTeller tool calls only; no commands or embedded methodologies |
| `assets/logo.svg` | Official DataTeller brand mark |

The package contains no executable code, secrets or customer data. Business methodologies and hook
instructions live on the server; connection recovery instructions are available locally before OAuth. Revoke access in DataTeller Settings > Plugin.
Claude and Codex manifest versions are updated together. A changed hook definition may
require another personal review in the client.

## Links

- Website: https://datateller.ai
- Privacy policy: https://datateller.ai/privacy

MIT license; see LICENSE.
