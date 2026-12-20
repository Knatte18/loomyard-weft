---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "The proposed function trims the hub suffix and would be applied to s.hub, which is already trimmed, so a hub directory named x-LYMHUB-LYMHUB would compare x against x-LYMHUB and drop its own alerts. tenting.LabelText only drops control characters and makes the text valid UTF-8; StartLabel and budgetSource.foreign both use it."
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
---

## Changes

- F1: the Bolt checkouts in `internal/shuttleengine/tenter_test.go` now lie under a hub directory `h-LYMHUB` (`boltDirInNewHub`), and the pane and code-run labels are literals.
  The unverified points hold: the fixtures accept the nested Bolt checkout.
  Red-checked: with the suffix trim in `StartLabel` broken, `TestRunner_StartsSessionsInTenter`, `TestRevivalLine` and `TestTentAccount` failed.
- F2: `_lym/landing/summary.md` says `**Door:** one-way` and states the rollback consequence under it.
- F3: `labelWords` writes the plain label when the hub name and separator pass half of the byte limit.
  `internal/agentname` sets no maximum strand-name length, so the half-limit condition is the one used.
  A row in `TestConfinement_Line` covers it.
  Red-checked: with the bound broken, `LabelsAPaneStartOfALongHubNameWithoutItsStrand` failed.
  The summary's design decision on the uncut strand name is updated to match.
- F4: `tenting.LabelText` is exported and used on both sides. No test added.
- F6: `docs/overview.md` names its own hub's starts and unlabelled starts.
- F7: an empty commit carries the `Loosened-Check` trailer with the reason.
- Self-check: `pattern/PATTERN-tent-exits.md`, the `TenterBudget` field comment in `internal/dobbyengine/loop.go` and the `LineWithEnv` doc comment now agree with the change, and the hub bound reads "half or more".

## Self-check

- fix-code-correctness, MEDIUM, the hub bound said "more than half" where the code takes exactly half: fixed.
- fix-code-consistency, LOW, `pattern/PATTERN-tent-exits.md` still said every budget event is sent: fixed.
- fix-code-consistency, LOW, the `TenterBudget` comment in `loop.go` said the same: fixed.
- fix-code-consistency, LOW, the `LineWithEnv` doc comment lacked the long-hub exception: fixed.
- fix-proposal, LOW, a strand name of 129 bytes or more can still pass tenter's limit beside a shorter hub name: deferred (see below).

## Disputed

## Deferred

- The verify gate `code-burler-fix` has not run over this change.
  The verify command failed three times after the fixes, and three reruns of `lym gate test --gate code-burler-fix` were refused too.
  The run's parent reports that the farm dropped at a WSL restart on `septim`, has ruled out `--host local` and `--host auto`,
  and will post once the farm is connected, when the same gate command is to be rerun.
  The refusal reads:
  its host is `farm`, and `no listed peer can take tier1: the peer septim: no farm is connected to the farm listener`.
  The diff's scope is the whole tree because `go.mod` changed, so the earlier passes over single packages do not stand in for it.
  No finding in the gate log points at the code, and nothing was changed for it.
  `go vet` passes on `internal/tenting`, `internal/dobbyengine` and `internal/shuttleengine`.
  Closing it needs the run's parent to get the farm on `septim` connected (`lym gate status` shows the cause) and the gate run again.
- fix-proposal LOW: `internal/agentname` bounds neither a role nor a slug, so a very long strand name can still make tenter refuse a pane start.
  Closing it needs a maximum strand-name length in `internal/agentname`, which is beyond this round's findings; the run's parent decides whether to file it.

## Handed to the parent

## Rulings
