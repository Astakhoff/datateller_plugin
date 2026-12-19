---
name: dt-manage-gtm
description: DataTeller Google Tag Manager. Use when the user wants to audit, configure, publish or roll back GTM tags, triggers, variables, workspaces or container versions in DataTeller.
---

# DataTeller: manage Google Tag Manager

## Connection first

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

Use this skill when the user asks to audit, configure, publish or roll back tags, triggers,
variables, workspaces or container versions of a Google Tag Manager container in DataTeller.

1. **Name the context.** Agree with the user on the DataTeller project and the GTM container
   before any call; work only with containers selected for that project.
2. **Read the method first.** Call `gtm_guide` (group `gtm.start`, visible from the start)
   and follow it. The method lives on the DataTeller server; this skill only points to it.
3. **Enable other groups only for the task.** See `gtm_guide(topic="groups")`; enable a hidden
   group with `datateller_enable_groups`, then restore only what you changed
   (`datateller_disable_groups`).
4. **Re-read before every new task.** Before each new task that changes GTM, request the
   method again instead of relying on an earlier copy. The method reports
   its `methodology_version`; a plan made under an older version is stale: make a new plan.

Rules that do not depend on the method version:

- Destructive changes go as plan first, then the user's confirmation in the chat; never try
  to get around the confirmation the tool itself asks for.
- Publish only the way `gtm_guide(topic="publish_and_rollback")` names, as plan first and
  then the user's confirmation in the chat; never work around it.
- `write_not_enabled` from `gtm_release_plan`/`gtm_release` is not a publishing ban: use
  `gtm_versions_publish`; enable `gtm.versions_admin` if `datateller_list_groups(module="gtm")` hides it.
- Other `write_not_enabled`: the change is off here; tell the user and do not
  make it with a tool the method does not name for it.
