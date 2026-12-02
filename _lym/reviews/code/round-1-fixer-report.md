---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "Proposed a row in TestRunFarmFallsBackAndRerunsLocally or a placeTier test of its own; made the placeTier test of its own, with a scripted farmLeaser in farmchoice_test.go, since no farmkit helper is needed to end and redial a connection and the test runs at tier0."
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
---

F4 is a `decision`-class finding held by the parent; this report leaves it out.

## Changes

- **F1** (`configreg: fix F1`): `wantMachineKeys` for gate in `internal/configreg/configreg_test.go` gains `farm.tier_parallel`.
  The review recorded the failing `TestModules_EveryTemplateKeyClassified/gate` before the change; it passes in the package run.
- **F2, F5, F7, F8, F9** (`gatecli: fix F2, F5, F7, F8, F9`, one commit, since all change `farmchoice.go`):
  - F2: `TestFarmAfterRedial` drives `farmAfterRedial` through a scripted `farmLeaser`.
    The listener, `lymtemp`, `state.WriteJSON` and their imports are gone.
  - F5: new `TestPlaceTier_FarmRequestLostWithTheFarm`, three rows with a scripted leaser and an unreadable pool, which sends the run to the farm.
    A farm redialing and a farm already back on a newer connection get the request again, so the run holds a farm lease and has no cause.
    A farm on the connection the request was made on keeps the failure as the cause after one request.
    Marked fixed differently: the proposed row in the integration test would need a farmkit helper that ends and redials a connection, which the fix text left unverified, and the scripted test needs none.
  - F7: `farmView.since` is filled from the listener's farm record, `machineWait.started` is set in `startWait`, and the grant case retries when `err == nil && (waited || refreshed.since.After(started))`.
  - F8: `farmAfterRedial` takes `deadline := time.Now().Add(farmlisten.RedialGrace)` and stops once `time.Now()` is past it, returning the last reading.
  - F9: the ticker case sets `farmUp = false` on a redialing error unless the current wait is on the farm.
  - The `placeTier` and `farmAfterRedial` doc comments follow.
- **F3** (`farmserve: fix F3`, two commits): `dialTimeout = 15 * time.Second` replaces the silence bound as the dialer's timeout in `serve.go`, and `doc.go` names it beside the dial loop's backoff.
  The handshake bound in `farmwire` stays on the silence bound.
  The second commit rewords the constant's comment to bound one candidate's dial, as the self-check showed that several unreachable candidates in a row can still exceed the grace.
- **F6**: `_lym/landing/summary.md` now reads `**Door:** one-way` and `**Blast radius:** gate`, and its tests, redial, design-decision and config text follow the code.
  `lym loom validate-description` reports ok.
  The file is under `_lym`, so it carries no commit of this round.
- **F10** (`gateslot: fix F10`, two commits): `decodeFarmTierParallel` takes the decoded tiers and `machineLayerApplies`, drops an entry for an undeclared tier with a warning, and `undeclaredTierParallelWayForward` takes the key path.
  `TestLoadConfig` gains a row for an undeclared tier, and the existing farm row declares its tiers.
  The `gateslot` and `gatecli` package docs name the drop and the retry.

Red-checks, each run with `lym gate test --tier tier0` on `./internal/gatecli` with a `-run` filter, tier0 reporting the tests ran:

- `TestFarmAfterRedial/AFarmRedialingIsWaitedForUntilItIsBack` fails with the loop condition of `farmAfterRedial` replaced by `false`: the call returned the redialing error with farm "".
- `TestPlaceTier_FarmRequestLostWithTheFarm/AFarmRedialingIsWaitedForAndAskedAgain` and `.../AFarmAlreadyBackOnANewerConnectionIsAskedAgain` fail with the retry condition replaced by `false`: one request made, want 2.
- `TestPlaceTier_FarmRequestLostWithTheFarm/AFarmAlreadyBackOnANewerConnectionIsAskedAgain` alone fails with the `since` clause dropped.
- Every break was restored by an edit, and `git diff` showed only the intended changes before the commit.
- The new `TestLoadConfig` row for the undeclared farm tier was not red-checked.
- The `configreg` expectation was not red-checked, since the review recorded its failure with the old value.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, LOW, `internal/gatecli/doc.go` stale on the local wait and the retry: fixed.
- fix-consistency, LOW, `internal/gateslot/doc.go` names only `gate.tier_parallel`: fixed.
- fix-consistency, LOW, `summary.md` stale on the retry, the local wait, the monotonic bound, F10 and the test row: fixed.
- fix-consistency, LOW, `summary.md` silent on the dial timeout: fixed.
- fix-proposal, MEDIUM, F3's comment claims a pass-level bound the code does not hold: fixed, the comment bounds one dial.
- fix-proposal, LOW, other tests may set `gate.farm.tier_parallel` for an undeclared tier: checked, none sets the farm key outside `gateslot/config_test.go` and `farmattempt_test.go`, which builds its own `FarmConfig`.
- fix-affected-set: no findings.

All four forks returned a report.

## Gate repair

The gate found comment lines the round added that wrapped mid-sentence or reached 120 characters, so no test had run.
One commit (`gatecli, gateslot: fix F2, F5, F7, F8, F10`) breaks each at sentence boundaries, one sentence per line, under 120 characters:
`internal/gatecli/doc.go`, `farmchoice.go` (the `placeTier` and `farmAfterRedial` docs), `farmchoice_test.go` (file header, `redialSignal`), `internal/gateslot/doc.go` and `tiers.go`.
Only comments changed.
The tier0 gate on `./internal/gatecli` and `./internal/gateslot` then ran and passed.

## Disputed

None.

## Deferred

None.

## Rulings

None.
