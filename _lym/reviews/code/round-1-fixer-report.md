---
dispositions:
  - id: F2
    disposition: fixed
  - id: F4
    disposition: fixed
---

# Code review round 1 — fixer-report

F1 and F3 are `decision`-class findings held by the parent; no ruling on either reached this round.

## Changes

- **F2** (`47208fd12`): in `docs/overview.md`, the `## Module dispatch` section now says an invocation reaching the mounted `lym tenter` subtree runs outside `RunRoot`, with no JSON envelope and no exit sweep, and exits with the status tenter's `cli.ExitStatus` answers.
  The sentence opening "All commands print JSON" now excludes `lym tenter`.
  `## Modules` gains a `tenter` bullet after `quarry`.
- **F4** (`f99b2eb8e`): `runTenterMount` in `cmd/lym/tentermount.go` keeps the error `root.Execute()` returns;
  when it is non-nil and holds no `*tentercli.ExitError`, it writes `lym tenter: <err>` to `root.ErrOrStderr()` before returning `tentercli.ExitStatus(err)`, as tenter's `cmd/tenter` main does.
  The root sets `SilenceErrors`, so cobra prints no duplicate line.
  No test added: no input reaches the path today, and the finding is no coverage gap.

Gate: `lym gate test ./cmd/lym` tier0 passed (480 passed, 0 failed). `go vet ./cmd/lym` and `lym loom lint-comments` clean.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
