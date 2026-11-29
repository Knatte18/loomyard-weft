---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The hand-over case sits above the restep and network-failure case, not directly after it: as proposed, a handed-over network failure took no class, since the rule table reaches a hand-over before a network re-step. The two failure paths of handOver also reclassify the stop, because a run that was not handed over must count as a halt."
  - id: F2
    disposition: fixed-differently
    reason: "Returning nil for every precondition-unmet stop would double-count batten's: internal/battenshed/create.go:157-161 returns a Halt Stuck with that prefix, which appends its own entry. Only a run told that its precondition halts leave no entry gets nil (new Deps.PreconditionHaltsLeaveNoEntry, set by loom, whose shed alone sets Restore)."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: disputed
    ground: premise false
    rebuttal: "A refused arbiter attempt's envelope has no loop object and no state, so its stop key is empty. ensureTracked returns early on an empty state, so no second identity opens, nothing is counted twice and no second halt key exists. The proposed reopenStop(key) would never match. The drive_test.go row that gives a refusal a loop object is synthetic."
    evidence:
      - internal/shedverbs/step.go:274
      - internal/shedverbs/step.go:299
      - internal/output/output.go:34
      - internal/sheddriver/stopidentity.go:136
      - internal/loomcli/drivewiring.go:368
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed-differently
    reason: "Skipping opened records only in matchChildRecords would turn each into a 'matches no stop' finding, and batten's matcher takes the first record at a key, so it had the same defect. readSettles drops opened records for both files instead."
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed
  - id: F15
    disposition: fixed
---

## What changed

- `2631ce49e` fixes F1, F2, F3, F5, F6, F7, F8, F10, F11, F12, F13 and F15.
- `ea07fb778` fixes F9.
- `27b2d92b9` holds the self-check's changes.
- A last commit rewraps the round's comments that wrapped mid-sentence or reached 120 characters, in `battenshed/rownotice.go`, `sheddriver/drive.go` and `sheddriver/stopidentity_test.go`. It changes comments only.
- F14 and the other summary edits are in `_lym/landing/summary.md`, uncommitted, since this round runs no git command on `_lym`.
- F5's unverified fact holds: `handBackRun` passes `h.Stop` to `Notify` (`internal/sheddriver/drivehandback.go:166`). `sheddriver.Stop` gained `HaltKey` beside `HaltStamp`, so batten's marker does not parse the stamp.
- Nothing was pushed.

Gate runs, none with a failure: tier0 over the changed packages, tier 1 over `loomcli` and `battencli`, and tier0 over `sheddriver` and `battenshed` after the comment rewrap.

## Self-check

- fix-code-correctness: no findings.
- fix-affected-set: no findings. Its note outside the lens, that no test pins loom's `PreconditionHaltsLeaveNoEntry` wiring: fixed with an assertion in `TestGoDriverDeps_CarryTheConfiguredNetworkWait`.
- fix-consistency, LOW, a handed-over network failure took no class although the docs said every hand-over is stale-build: fixed differently, by changing the code to match the docs (see F1) and adding a row.
- fix-consistency, LOW, package doc and `Deps.StopRecord` comment missed the unreadable-record case: fixed.
- fix-consistency, LOW, `CountAtRow`'s list of uncounted waits missed the hand-over: fixed.
- fix-consistency, LOW, `historyfold_test.go` kept the old halt-key shape: fixed.
- fix-consistency, LOW, the summary's Tests section was stale: fixed.
- fix-proposal, LOW, an unreadable record can still double-count on the routes that do not step first: disputed, every fix worse (below).
- fix-proposal, LOW, nothing pinned that the driver fills `HaltStamp` and `HaltKey`: fixed in `checkHandBackStamp`.

## Disputed

- **F4**, premise false: see its rebuttal and evidence above.
- **Self-check, unreadable record on non-step routes**, every fix worse. The premise holds: a resumed open attempt or a refused blocked start opens a new identity over a corrupt record, which can count an entry-less stop twice.
  - Opening no identity there would drop the `settle:` stamp from that hand-back (`internal/sheddriver/stopidentity.go`, `recordHalt` returns no facts without an open stop).
  - Reusing the latest identity the settle records hold at the key would undercount: successive entry-less stops share one stop key (`TestGoDriver_RepeatedFailedHandBacks`).

## Deferred

None.

## Rulings

None.

## Observed, outside this review's findings

- The hand-back after a refused arbiter attempt is built from the empty-key stop described under F4. It records no facts and its notice carries no `settle:`, and its hand-back record names no row, so an escalation's Awaiting entry is not counted through it. The decision record asks every hand-back to carry the facts.
- When reading the facts of a fresh awaiting stop fails, that hand-back carries no class and no stamp, since no record holds one yet.
