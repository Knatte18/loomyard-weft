---
dispositions:
  - id: F2
    disposition: fixed-differently
    reason: "The proposed line passes the 120-character comment limit, and its condition, dependencies the farm request carried, reads as dependencies sent. The code counts a language whose dependencies were read even when they could not then be sent, so the doc says that in a sentence of its own."
  - id: F3
    disposition: fixed-differently
    reason: "The proposed condition, dependencies the run sent, is false: internal/gatecli/farmattempt.go drops a language's dependencies it cannot send after the carried languages are already fixed from the read, so that language still counts. The doc names the read instead."
---

## Changes

- F2, `internal/gatecli/farmdoc.go` (fixed differently): the package doc adds that a language `gate.farm.toolchains` names counts when this machine could read its dependencies, even if it then could not send them.
  Not made: the proposed replacement line, for the reason in the frontmatter.
  Commits `7b57016f1` and `0f0bbcdb6`, the second from the self-check.
- F3, `docs/gate-farm.md` (fixed differently): the user doc adds that such a language counts only when the run could read the dependencies its lock files name, so `typescript` does not count without a readable `package-lock.json`.
  Not made: the proposed "whose dependencies the run sent".
  Commit `6ebc550a8`.

No test was added or changed, so nothing was red-checked.
`lym loom lint-comments` passed before each commit, and `go build ./internal/gatecli` passed for the commits that change Go.
No test gate was run, since the changes are prose only.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW, "farm request carried" can be read as "sent": fixed as proposed, in `0f0bbcdb6`.
- fix-proposal, MEDIUM, the same sentence: fixed as proposed, with the lens's wording, in `0f0bbcdb6`.

The fix-proposal lens also noted, outside its scope, that the `farmPrograms` comment in `internal/gatecli/farmroute.go` has a similar ambiguity.
It is unchanged: no finding of this round names it, and this fix did not touch it.

## Disputed

None.

## Deferred

None.

## Rulings

None.
