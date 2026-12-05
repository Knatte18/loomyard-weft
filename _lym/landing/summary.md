# Add account-directory trial: launch flags, not Landlock, stop hooks

Trial 5 of `landlock-trials-2026-12.md` found a hole in the closed area.
An agent with write on its Claude Code account directory can replace the `settings.json` link and remove the `plugins` link.
The next session on that account then loads the agent's hooks and plugins instead of lym's.
This change measures which layouts and Landlock grant sets close the hole while a session still runs and keeps its login.
It changes no lym code.

## What is added

- `docs/research/platform/account-dir-trial-2026-12.md`, the report, linked from `docs/research/README.md`.
  `landlock-trials-2026-12.md` gains a pointer to it.
- `docs/research/platform/account-dir-trials/session/main.go` runs one real Claude Code session over a copy of an account directory,
  on a pseudo-terminal under `strace -f -e trace=%file`: a start, one short turn and `/exit`.
- `docs/research/platform/account-dir-trials/grants/main.go` starts no session.
  It replays a session's writes and an agent's acts over a stand-in tree under seven grant sets.
- `account-dir-trials/run.sh` and the raw output of every run under `account-dir-trials/data/`.

## Findings

- No grant set does it.
  Claude Code saves the login by making a lock directory in the config directory, making a temporary file there,
  and renaming it over `.credentials.json`.
  `.claude.json` is saved the same way.
  The rights that save needs on the directory are the rights that replace a link in it.
  Three layouts that withhold them each ran a full session, and in each the login save failed.
- Managed settings with `allowManagedHooksOnly` stop the agent's settings hook and lym's own `--settings` hooks with it.
  A planted memory file, skill, command, subagent and MCP server still load.
- The recommended design keeps the config directory writable and stops sessions loading from it.
  Every launch line carries `--setting-sources project,local` and `--strict-mcp-config`, and one `--plugin-dir` per plugin.
  lym would carry the operator's user settings in the run's `--settings` document and the memory in `--append-system-prompt-file`.
  Both would be read from a directory the area may only read.
  In the one session that ran it, none of the planted settings hook, `CLAUDE.md`, skill, command, subagent or MCP server loaded.
  The launch's own hooks, plugins and memory loaded, and the login was saved.
- The report lists each difference from the closed area's decisions on the config directory, plugin installation, the launch line and read grants.

## Design decisions for the reviewer

- The design does not guarantee that no area process can change what the next session loads.
  An area process can still change what the next session loads through the `.claude.json` keys other than MCP servers,
  the worktree's `.claude/` files and the directories above it, the run's `--settings` file, and the auto-memory file.
  The report's last section states each of these.
- Where the read-only directory lies and who fills it was not tried.
  The report suggests a per-hub directory filled by `lym area start`.
- A token renewal could not be observed without logging the real account out.
  The login save measured is the account-id save, which the installed binary's bundled source sends through the same store function.
  That reading was done by hand and is not in the data.

## To check by hand

- The report's section 5 rows for paths the session looked up under the flags but that no trial planted.
  They read "not tried", and the design's coverage of them is unverified.
  These include the directories above the working directory, `projects/<project>/memory/MEMORY.md` and the other config-directory paths it lists.
- The report's recommendation rests on one session, run once and under no Landlock restriction.
  No session combined the flags with the Landlock grants of the restricted sessions.
- Each trial binary should run twice.
  The session binary ran once per layout, so that six sessions could cover six layouts.
  The grant set trial ran twice, and its two outputs match line for line.
- Re-run `docs/research/platform/account-dir-trials/run.sh` on another Claude Code version to see whether the lock-and-rename login save holds.
  The measurements are of one version on one machine.

## Merge danger

**Door:** two-way
**Blast radius:** docs
