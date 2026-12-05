# Research: keeping an area agent out of its next Claude session

Adds the study `docs/research/platform/account-dir-trial-2026-12.md`,
the two standalone programs behind it under `docs/research/platform/account-dir-trials/`, and their output under `data/` there.
No production code changes.

The study follows trial 5 of `docs/research/platform/landlock-trials-2026-12.md`:
an agent in a closed area that may write its Claude Code account directory can swap the directory's
`settings.json` and `plugins` links for entries of its own, and the next session loads them.
It asks for a layout and a Landlock grant set that stop this while a session still runs and keeps its login.

## What was measured

- `session/main.go` runs one real Claude Code session over a copy of an account directory,
  on a pseudo-terminal under `strace -f -e trace=%file`, and digests the trace.
  Six sessions ran on Neve, kernel 7.3.0-1007-oem, Landlock ABI 11, Claude Code 2.1.337, one per layout.
- `grants/main.go` starts no session.
  It replays a session's writes and an agent's acts over a stand-in tree under seven Landlock grant sets.
  It ran twice, and both outputs are the same line for line.

## What the report finds

- Claude Code replaces both `.credentials.json` and `.claude.json` by rename.
  Each goes through a new temporary file, under a lock directory made in the config directory.
  The earlier study left this open for `.credentials.json`.
- No Landlock grant set closes the hole.
  The login save needs the rights to make and remove a file and a directory in the config directory itself,
  and those rights also replace a link there.
  Three restricted layouts each ran a full session, and the login save failed in each:
  write on named entries only, a read-only config directory with links into a state directory,
  and that directory with the lock directory allowed.
- Managed settings with `allowManagedHooksOnly` stop an agent's settings hook.
  They also stop the hooks of the launch's own `--settings` file and of plugins,
  and a planted memory file, skill, command, subagent and MCP server still load.
- A session started with `--setting-sources project,local`, `--strict-mcp-config` and one `--plugin-dir` per plugin
  loaded none of six kinds of planted file.
  It ran the hooks of its `--settings` file, loaded its plugins and memory from the paths the launch named, and saved its login.

The report recommends that last design: keep the area's config directory writable and change the launch line,
with the operator's settings, memory and plugins read from directories the area may only read.
It lists each difference from decision D10 of the closed area's design,
and what the design leaves open, the worktree's own `.claude/settings.json` among it.

## Design decisions

- The cap of six real sessions gave each layout one run, so only the grant set trial is a repeated result.
- A token renewal was not observed, since the account's token had hours left and a renewal in a copy would log the real account out.
  The copied login lacked its account ids instead, which makes Claude Code save the login file at its start without renewing the token.
  The bundled source sends that save and a renewal's save through the same store function.
- Writing `/etc/claude-code` needs root.
  The managed settings file was mounted over `/etc` in a user namespace of that one session.
- Three trials go beyond the layouts first listed, because the first results pointed to them:
  the config directory with only the lock directory rights, the grant set without the right to remove a file,
  and the launch flags.
- The programs were started from a pane of a hub's tmux server, with `TMUX` taken out of their environment,
  and worked in directories under `/tmp`.
  They restricted only processes they started.
- The earlier study's preamble and index entry now name this study; its status stays `open`.

## Merge danger

**Door:** two-way
**Blast radius:** docs
