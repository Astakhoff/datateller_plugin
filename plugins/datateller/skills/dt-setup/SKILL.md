---
name: dt-setup
description: DataTeller plugin setup, installation from a GitHub link, updates and sign-in recovery for Codex and Claude Code. Also use for DataTeller connection checks in Claude and ChatGPT.
---

# DataTeller: setup

## Target first

Honor the requested client and profile. If unclear, ask once. This skill runs after installation.
For first install in another Codex desktop or Claude Code client, share the README at
https://github.com/Astakhoff/datateller_plugin and use that client's plugin manager.
Verify the source. Stop on a mismatch or policy block. Reuse an existing install.
The user approves installing datateller@datateller and decides whether to trust hooks.
Never require a login here or claim verification here for a different target.

## Installed plugin

Check only this plugin's status and tools. Never use a separate MCP even to read the guide.

Before OAuth, on confirmed missing authorization or `reauthenticationRequired`, immediately say in the user's language:
"Connect DataTeller through its installed plugin card to continue; if connected before, sign in again."
Use **Connect** only if offered there, or the client's native auth action; never invent controls or links.
Pause dependent calls; request sign-in once per recovery, without retry loops. Do not call this a service failure.
Never suggest a terminal, reinstall, secrets or config edits. If all tools are absent without an auth signal,
say the cause is unknown. Ask once: "Open the installed DataTeller plugin card. If it offers Connect or Sign in,
connect there personally; then tell me so I can verify this connection and continue." If it already shows
connected, report that the tools are unavailable without guessing the cause; do not request sign-in again. One missing tool with working whoami
is not an OAuth failure: check groups, selected project, enabled module and permissions first. After connection,
use the available read-only `datateller_whoami` on that same connection, keep the selected project, then resume
the original task and read its method. Do not restart completed setup.

The user signs in personally. The methodology is unavailable until connected; do not invent it.
After OAuth, read `datateller_plugin_setup_guide(section="common")`.
Follow its routing rules to identify the user's target client, then read only one section
of the same tool: `section="claude"`, `section="codex"` or `section="chatgpt"`.
Follow the returned guide. Skip completed steps. Never guess a client.
Do not declare readiness without verification.
