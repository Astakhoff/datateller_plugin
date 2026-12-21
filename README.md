# DataTeller plugin for Claude and Codex

This public repository contains one DataTeller plugin: catalog, metrics, reports,
access, Google Tag Manager and monitoring through the shared MCP entry `https://app.datateller.ai/mcp`.

## Install from this repository

DataTeller is distributed through [this GitHub repository](https://github.com/Astakhoff/datateller_plugin)
outside the public plugin directory. The MCP address above is for data access.
Use the repository link to install the plugin. You can paste this request into
**Codex desktop** or **Claude Code** before you have the plugin.

```text
Help me install the DataTeller plugin from https://github.com/Astakhoff/datateller_plugin in this client. Use its plugin manager and check the source first. Reuse an existing installation. Leave installation approval, sign-in and trust to me. Then use dt-setup to verify the plugin connection without switching to a separate MCP server.
```

The message asks for guidance. The client still needs permission to add the source
and install the package. If your organization blocks external sources, stop and
check with its administrator. If a source named `datateller` points elsewhere,
do not replace it or install from it.

### Codex desktop

1. In **Plugins**, select the `datateller` source. If it is missing and your client
   offers adding a GitHub source, use the link above or `Astakhoff/datateller_plugin`
   for an owner/repository field. If that option is absent, a local source works only
   if you already have a local copy of this entire repository and your policy allows
   local sources: open it as a project, restart the app if needed and look for its
   marketplace in **Plugins**. You do not need a terminal for this. Otherwise this app
   version offers no supported way to add the source; stop there.
2. Open **DataTeller** in that source. Choose **Install** or **+** if offered.
   If already installed, check that it is enabled in this profile. On Windows,
   stay in the same environment for setup and verification.
3. Complete sign-in when prompted. In a new chat use **Setup** if offered or ask
   Codex to run `dt-setup` from DataTeller. If setup is already open, continue there.
   Review hooks separately in the composer or **Settings > Hooks**. You decide
   which hooks to trust.

If you are already using the **Codex CLI**, open `/plugins` in that session.
If the verified source is missing, stop there. Otherwise, install DataTeller
only if needed and check that it is enabled. Start a new session to verify
the connection.

### Claude Code

In interactive Claude Code, check **Marketplaces** and **Installed** in `/plugin`.
If already installed, check that DataTeller is enabled and continue to sign-in.
Verify the source before entering install commands yourself. From version 2.1.339,
commands specifying the source may install for your user without a second prompt.
To review details and choose a scope, use **Discover** in `/plugin` after adding
the source.

For a first installation on 2.1.275 or later, you can add and install in one step.

```text
/plugin install datateller --marketplace Astakhoff/datateller_plugin
```

Alternatively, use these two steps. Skip the first if the source is already added.

```text
/plugin marketplace add Astakhoff/datateller_plugin
```

```text
/plugin install datateller@datateller
```

Check **Installed** in `/plugin`.
If the change is pending, use `/reload-plugins` or start a new session.
In the desktop **Code** tab, use **+ > Add plugins** or **Plugins > Browse plugins**
in a supported local or SSH session. Use the same repository if adding a source is
offered. The desktop Code tab does not support plugins in WSL sessions.
Ordinary Claude Chat has different controls.

For sign-in, use the plugin's connection. In interactive Claude Code, open `/mcp`
and select the DataTeller plugin server if it needs authentication. Start
`/datateller:dt-setup` when available, or select the skill from the client.

### Claude chat and Cowork

In claude.ai or the Claude desktop app, open **Customize > Plugins** (or **Plugins**
in the sidebar) → **Add** → **Add marketplace**, enter `Astakhoff/datateller_plugin`,
then add **DataTeller**. The plugin is saved to your account and also appears in Cowork
and in Claude Code signed in to the same account — do not install it again there.
Chat does not run plugin hooks.

### Verify or update

Sign in personally and choose projects. Keep the same client and connection.
Setup uses the read-only `datateller_whoami` check. A working separate connector
cannot verify this installation. For updates, check the installed version, use the
update action offered for DataTeller and verify the loaded version in a new session.
In claude.ai, use **Check for updates** for the marketplace you added.
Refreshing a marketplace alone does not confirm a plugin update.

## Connection types

| Surface | Connection and methodology |
|---|---|
| Claude Code / Codex desktop | Local public package and OAuth; `claude` / `codex` section |
| Cowork | Install from the marketplace in Cowork and connect through OAuth. See `claude`. |
| Claude Desktop Chat | Use the `claude` section. Local hooks do not run in Chat. |
| Claude.ai, desktop or mobile browser | Remote MCP and OAuth; `claude` section, without local hooks |
| ChatGPT, desktop or mobile browser | Custom MCP through ChatGPT's interface and OAuth; `chatgpt` section |

Availability depends on client capabilities and account policy. After connection,
the single `datateller_plugin_setup_guide` supplies current steps and readiness boundaries.
Advertised UI support does not prove form display; verify each surface separately.

Contents and prerequisites: [Plugin README](plugins/datateller/README.md).

| Path | Contents |
|---|---|
| `.claude-plugin/marketplace.json` | Plugin catalog |
| `plugins/datateller/` | DataTeller package |

This repository contains no executable code, secrets or customer data. The package is
published from DataTeller's main repository; direct edits to this copy are replaced
on the next release.

Website: https://datateller.ai · Privacy: https://datateller.ai/privacy

MIT license; see LICENSE.
