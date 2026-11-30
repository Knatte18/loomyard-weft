---
round: 2
focus:
  - "In `internal/gatecli/scope.go` (`tier0BaseScope` and the `--tier0-base` branch of `computeScope`) and `internal/gatecli/scopes_integration_test.go`: which of these branches does a test reach, and would each test fail if its branch were removed: no kept tier0, a scoper other than go, an inert-only diff, a derivation that falls back to whole, and an empty all-scope result taking precedence?"
  - "Wherever the diff describes the revision passed to `--tier0-base` (`_lym/landing/summary.md`, the comments and log text in `internal/landingshed`, `internal/gatecli/doc.go`, `pattern/PATTERN-gate-slot.md`, `internal/gateslot/template.yaml`): does the wording match what `readMergeBefore` reads, including when an earlier merge-in already brought parent commits, and what the narrowed diff therefore holds?"
  - "When a `--tier0-base` flag is appended to a call that carries explicit targets, as a darn tree-scoped Finalize call does: what runs, what do the command's stderr, the Finalize log and the verified-tree record say about it, and do the docs agree?"
  - "In the `test` command's help text in `internal/gatecli/cli.go`: compare it with the review base and settle whether any sentence the answer key did not ask to change was dropped or weakened."
  - "In `_lym/landing/summary.md` `## Merge danger`: does the door call hold, given how the review base's `passedByAnotherCall` reads a verified-tree entry whose command is the key's own call with `--tier0-base` added?"
  - "In `internal/gatecli/doc.go` Scope section: does it state which scope form each tier of a `--tier0-base` call records, including tiers that run whole?"
---
