---
dispositions:
  - id: F1
    disposition: fixed
---

# Fixer report, code round 2

## What changed

Commits `bdae58307` (F1) and `7f61793e1` (F1, self-check findings).

- `internal/fabricengine/hostgit.go`: `addInOwnStart` runs a stage's add through a second runner and returns after its `Close`.
  `stageThroughCopy` and `treeOverTip` use it, each before its `refuseGitlinks`; `h.runner` stays running during the add.
- `internal/gitexec/runner.go`: each shell start gets a fresh secret on the first line of its stdin.
  Every request and answer line carries it.
  The shell exits on a request line without it before running any script, and the host breaks the runner on an answer without it.
  The shell unsets `secret` and `key` before reading into them, so neither reaches git's environment.
- `Runner`'s doc and `internal/gitexec/doc.go` state what the secret relies on: Yama's `ptrace_scope` of 1 or more, and the wrapper's PID namespace.
- Start counts corrected in the `HostGit` doc, `OpenHostGitFor`'s doc, `internal/fabricengine/doc.go` and `_lym/landing/summary.md`.
  The summary also drops the `NewConfined` and `TestRunWrapped_…` claims and records the freeze-hold bound below.

A records commit runs two adds, so it starts tenter three times.
The later parent ruling quoted in the finding says a stage step twice and every other step once, and also names the records stage's add.
The code follows the review's `fix`, which asks for both adds, and the summary states the count of three.

While a git runs, the shell holds its pipes under higher descriptors, and fds 0 and 1 are the request's spool files.
The pipes are still open to a git's child, so the test finds them by direction.

The finding's unverified point, whether another confined git can start a program, was not checked.
The secret covers every answer and leftovers are ended after each git, so the fix does not rest on it.

## Tests and red checks

Both are subtests of `TestRunner_StartsGitThroughTheWrapperWithLymsOverrides`.

- `ALineAGitsChildWritesOnTheShellsPipesFailsTheRunner` (forged answer and forged request).
  With the shell's key check and the host's secret prefix removed, both rows failed with `Run and Close … = nil; want an error`.
- `AGitsChildGetsNoVariableTheShellReadsTheSecretInto`.
  With `key` left out of the `unset`, it failed: the child printed `unset UNPKZMF5ZJ4GC3FV7BTNNKCTTQ`.

No test pins that an add runs in a start of its own.

Last gate runs, all passing: `--guards` on `gitexec` (the second commit) and on `gitexec` and `fabricengine` (the first),
and tier 1 on `gitexec` and `fabricengine`.
Tier 1 on `gitrepo` passed before the second commit's last test edit.

## Self-check

- fix-code-correctness, MEDIUM, an inherited `key` variable carries the secret to git: fixed.
- fix-code-consistency, MEDIUM, the summary's start count is false for a records commit: fixed.
- fix-code-consistency, LOW, the secret's conditions are missing from the package doc and the PID-namespace condition from `Runner`'s doc: fixed.
- fix-proposal, LOW, a `git_check` start registering between the runner's start and an index stage's add refuses the add on the stage's own index lock: fixed, by recording it in the summary as a known bound, as the lens proposed.
  The stage is refused with the index unchanged and a retry works; the second start that causes it is what the ruling requires.

## Disputed

## Deferred

## Rulings
