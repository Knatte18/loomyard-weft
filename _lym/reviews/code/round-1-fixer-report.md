---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
---

## Changes

- F1 (commit "shedadapters: fix F1, F2 …", then "docs: fix F1 …"):
  named the carried-grant case at each site the review listed:
  `docs/overview.md` (new line, indented into its list item after the self-check),
  `internal/loomcli/circling.go` help text,
  `internal/arbiterstop/budget.go` `MayContinue` doc,
  `internal/shedadapters/doc.go`, the `capgrant.go` header, and the `bouncer.go` `atHardCap` doc (kept on one line).
  The `budget.go` and `capgrant.go` wording was split into short sentences so `lym loom lint-comments` passes.
- F2 (commits "shedadapters: fix F1, F2 …" and "shedadapters: fix F2 …"):
  `HardCapGrant` gained `Generation` (`omitempty`), set by `RecordHardCapGrant` from the generation record when one exists.
  `GrantedHardCap` returns `hardCap + 1` for a grant whose generation differs from the run directory's.
  A grant or run directory without a generation still falls to the digest check.
  Test: `TestRecordHardCapGrant` row "a grant carried into a later generation raises the cap by one" (escalation at round 2, cap 1, same escalation bytes carried).
  Red-checked: with the generation branch disabled the row failed with `GrantedHardCap(1) = 3; want 2`; restored, and `git diff` showed no break left.
  The table gained a `round` field, and the run layout now lays out rounds 1..round, which `ResolveRound` needs.
- F3: reworded the `extraRound`/`granted`/`grants` comment in `internal/loomcli/circling_test.go`; the stub is unchanged.

## Self-check

Forks: fix-code-correctness, fix-code-consistency, fix-proposal; all three returned a report.

- fix-code-correctness — no findings.
- fix-code-consistency — LOW: the `docs/overview.md` line sat at column 0 instead of inside its list item. Fixed as proposed (indented two spaces).
- fix-proposal — MEDIUM: `ReadEscalationFacts` still set `GrantCarried` from the digest alone, so the arbiter's facts called a generation-carried grant fresh while the cap treated it as carried.
  Fixed differently from F2's proposal, which named only the cap: a shared `grantFromOtherGeneration` in `capgrant.go` now serves both `GrantedHardCap` and `ReadEscalationFacts`.
  Test: a row in `TestReadEscalationFacts` ("a grant recorded in an earlier generation is carried over the same escalation bytes").
  Red-checked: with the generation term removed from `GrantCarried` the test ran and failed (`GrantCarried:false`); restored, and `git diff` showed no break left.
- fix-proposal — LOW: `RecordHardCapGrant` and `GrantedHardCap` now fail on a malformed generation record. Disputed, ground `every fix worse`: see Disputed.

## Disputed

- Self-check LOW (fix-proposal, malformed generation record), ground `every fix worse`.
  Swallowing the read error would hide a corrupt record and let a grant read as fresh, which the cap and the facts must not do.
  The other readers of the file, `liveSettleRecord` at `internal/shedadapters/settlerecord.go:192-195`, already return the same error.
  The change ships the error through `grantedHardCap` as a Warn with an unraised cap, as an unreadable grant does.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
