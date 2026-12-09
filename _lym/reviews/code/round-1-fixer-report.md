---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: The proposal's own change was made (a `promptCacheTTL` parameter on `writeOpenFiles` writing the gate rule under one hour, the no-board branch narrowed in `doc.go`), but the test rows differ from the proposal. The proposed 5m and 1h rows did not reach the append-prompt file, since they had no board, so both rows now set `board`. The 5m row's role changed from `orch` to `explore` because the shared creel-file check hard-codes the status-line kind `explore`.
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
---

## Changes

- F1, `internal/shuttleengine/claudeengine/command.go`: `writeOpenFiles` takes `promptCacheTTL` and writes the gate rule after the trust sentence when it is not `1h`.
  `OpenLaunch` passes its resolved TTL.
- F1, `doc.go`: the sentence now says the appended prompt carries the rule, and that an opened session in a hub with no board carries no appended prompt and gets none.
- F1, `command_test.go`: the `TestOpenLaunch` rows for the mapped 5m TTL and the 1h default set `board`, and `checkOpenCreelFiles` takes `wantGateRule` (true unless the exported TTL is `1h`) and asserts the append-prompt file's exact text from literals.
  The row's `check` now runs before the board early return, so the mapped row's resume-line check still runs.
  Red-check: with the branch disabled (`promptCacheTTL == "break"`), `TestOpenLaunch` failed in 7 rows at `command_test.go:706`, the append-prompt file missing the rule.
  The restore left no break text in `git diff`.
- F2, `docs/overview.md`: the subagent, fork and helper sentence replaced as proposed, plus a clause that an opened session in a hub with no board is not told (a self-check finding).
- F3, `contracts/stencils/stencils.go`: the comment now reads "The writer runs the gate in it, and its subagents run none."

## Self-check

- fix-code-correctness, no findings.
- fix-consistency, no findings.
- fix-proposal, LOW: the overview sentence reached wider than `doc.go` for a no-board open; fixed by adding the clause to `docs/overview.md`.
- fix-affected-set, no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
