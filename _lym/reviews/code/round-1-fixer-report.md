---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The proposed text names only the caches' bound, but a trim hold also covers free space under its floor; it also says an update hold lasts until the holders end, while the hold stays through the restart and lifts when the update is given up."
  - id: F3
    disposition: fixed-differently
    reason: "The proposed text ties the check to the listing time, but usedSince compares against unusedSince, so the doc names that bound."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
---

## Changes

- F1: `lymnet/farmserve/scheduler.go`, the trim hold text now says new runs wait for a trim to lift it, a live one beside the runs or a full one once the active runs end.
  `_lym/landing/summary.md` quoted the old wording and now matches.
- F2 (fixed differently): `lymnet/farmwire/runmessages.go`, the `QueueReport.Hold` doc states when an update hold and a trim hold end.
- F3 (fixed differently): `lymnet/farmserve/trim.go`, the `removeLeastRecentlyUsed` doc says a live trim checks each chosen build cache file again and keeps one used since `unusedSince`, or one it cannot stat.
- F4: deleted the line in `_lym/landing/summary.md` saying the changed tests were not run.
  `.lym/verify/verify-1.log` shows `TestChooseMachine`, `TestScheduler` and the live-trim test passing.
- F5: `_lym/landing/summary.md` blast radius is `gate`.

No test was added or changed, so no red-check applies.
`lym loom validate-description` and `lym loom lint-comments` passed.
The last `lym gate test --guards ./lymnet/farmserve ./lymnet/farmwire` passed on the final code.
It did not run the integration test in `ramroot_integration_linux_test.go`, which asserts only the hold text's unchanged prefix.

## Self-check

- fix-code-correctness, MEDIUM, `trim.go` doc had lost its lower time bound: fixed.
- fix-code-correctness, MEDIUM, `runmessages.go` update-hold sentence was false: fixed.
- fix-code-consistency, MEDIUM, `runmessages.go` update-hold sentence (same as above): fixed.
- fix-code-consistency, MEDIUM, `trim.go` doc lower bound (same as above): fixed.
- fix-proposal: no findings.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
