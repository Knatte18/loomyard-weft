# Research: try Landlock in standalone binaries on Neve's ABI 11 kernel

Neve now runs kernel 7.3.0-1007-oem, which answers Landlock ABI 11.
This change tries Landlock there before any more area code goes into lym, since a wrong ruleset in a lym process
could lock lym out of its own files and sockets.

## What is added

- Seven `//go:build ignore` programs under `docs/research/platform/landlock-trials/`, one per question:
  inheritance and scope, socket grants, tmux across domains, the toolchain under the area's allow list,
  linked account directories (issue #356), threads with the seccomp filter, and failure modes.
- `run.sh` beside them, which builds them and runs each twice, each run in its own directory under `/tmp`.
  It refuses to start inside tmux, and only processes the trials start are restricted.
- The raw output of the runs under `landlock-trials/data/`.
- The report `docs/research/platform/landlock-trials-2026-12.md` and its entry in `docs/research/README.md`.
- An allowlist entry for the trials' directory in each of the working-directory scan (`internal/lymcwd`)
  and the link-call scan (`internal/fslink`).
  No lym production code changes.

## What the trials found

Every design assumption the trials reached holds.
The `DIFFERS` lines in the data are faults of the trials themselves, and the report explains each.

Two results go beyond what the design states, and need the operator's answer before more area work:

- An agent that may write an account directory can replace its `settings.json` link with a file of its own,
  and can remove its `plugins` link, though it cannot write through either.
- A descriptor opened before the restriction keeps its write and truncate rights after it.

The trials also show that Go's `exec.Cmd.Run` with no output set needs write access to `/dev/null`,
and that under the allow list Go's telemetry file is denied while Go carries on.

## Design decisions

- The programs are standalone and outside the production build, so a faulty ruleset cannot restrict a lym process.
- The report is a snapshot of runs on one machine.
  An assumption no trial measured is marked unmeasured rather than holding.

## To check by hand

- The domain of a command sent through `detach-client -E` is unmeasured: `runReport` in `tmux-domain/main.go`
  shows that it runs restricted, not whether in the attach client's domain or the server's.
  Check that section 3 and the design table of the report claim no more than that.
- Whether the area fails loud on a missing path is unmeasured: the `rule-on-missing-path` case in
  `failure-modes/main.go` exercises the trial's own `newRuleset`, and no trial runs the area's ruleset builder.
  Check that the report's design table claims no more than that.
- Whether a nested domain reaches a socket made in its outer domain without a grant is unmeasured, through a fault
  in `socket-grants`.
- Whether Claude Code replaces `.credentials.json` by rename is unmeasured: no token refresh fell between the runs.
  `account-links -account <account directory> -watch <duration>`, run across a refresh, would show it.
- What `ls`, `git status` and `go env` print in a working directory the ruleset leaves out is unmeasured:
  the trial's shell never started.
- `run.sh` changed how it finds the repository after the recorded runs, and has not been run since.
  A run from a shell outside tmux overwrites the files under `data/`.

## Merge danger

**Door:** two-way
**Blast radius:** docs
