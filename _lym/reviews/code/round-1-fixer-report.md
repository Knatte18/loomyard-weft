---
dispositions:
  - id: F1
    disposition: deferred
    reason: "The finding needs a rewrite of the decisions in scopes_integration_test.go, test_integration_test.go and detachfront_integration_test.go (about 5,300 lines) into code that does no I/O, and the review itself names which of their decisions can move without I/O as unverified. That is a task of its own, not a fix round; the parent must decide whether to open it, or to accept the figures reached (tier1 75.6 s, tier2 67.0 s) against the Goal's 20 s and 30 s. The change description now names the figures reached and says the targets stay unmet."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
---

# Fixer report, code review round 1

## What changed

Commits, one per group of findings:

- F3, `internal/gatecli/farmroute_test.go`: `TestFarmBar` has every removed row of the base table again, each asserting the cause text it asserted there.
  Two rows are new, for an inherited slot and for copies, with an `inherited` and a `copies` field on the row struct that set the `execution` and the request.
- F4, `internal/gatecli/farm_test.go`: `TestListenerDrainCause` is restored unchanged from the base.
- F9, `internal/farmcore/listener.go`: `MayStartListener`'s doc no longer names the host check its caller makes.
- F2, `docs/research/speed/test-time-remeasure-2026-12-06/report.md` and `docs/research/README.md`: a clause for `internal/gatecli` in the outcome block and in the index entry.
  Both still end "no other ranked package has been acted on yet", which holds.
- F5 and F6, `internal/gatecli/farm_integration_linux_test.go` and `internal/gatecli/farmrun_integration_linux_test.go`, one commit since both touch the second file:
  - `TestFarmListenAuthenticatesTheFarm` runs the listen refusals for a directory outside a hub, the farm off, no listen address and no token, in the base order, before it starts the listener.
    The corrupt-token loop stays out, since `TestEnsureFarmToken` covers it.
  - `TestFarmListenerLifeCycle` calls `checkNoListenerStartsWithoutBothFarmKeys` before `rig.pair`: one gate call with no listen address and one with the farm off, each followed by the check that neither the state file nor the log exists.
    Both calls are made, not the one the fix names, since `MayStartListener`'s listen-address fact and farm fact are both wired in `run.go`.
  - `TestFarmFlowsOnOneLiveFarm` sets `gate.slots` to 1 before `rig.pair`, and `showAWaitThatMovesToThisMachine` no longer writes it.
    The fix's first option held: every flow passed under one local slot, and the status flow's `Held` assertion needed no change.
- F7 and F8, `_lym/landing/summary.md` (a run record, edited and not committed): the crash bullet names what the range's commits found;
  the figures carry the note that a failed run does not compare with a passing one, the summed-time sentence rests on the passing runs, tier2 gives no sums, and the "After" column names `fa1524166`.
  The description also now states the farm tests' checks as they stand after F3, F4 and F5, notes that the fixes were not re-measured, and states the figures reached for the unmet targets.
  `lym loom validate-description` answers ok.

Verification:

- Tier0: `TestFarmBar`, `TestListenerDrainCause` and the `farmcore` listener and placement tests pass.
- Tier1: `TestFarmListenAuthenticatesTheFarm`, `TestFarmListenerLifeCycle` and `TestFarmFlowsOnOneLiveFarm` pass.
  The whole package was not re-run at tier1 or tier2, so the figures were not re-measured.
- `lym loom lint-comments --base ca6711c31d5f366efad091bee27bd1e8fedaaab9` answers ok.

Red-checks, each break made in the working tree after the commits, restored by editing back, with `git diff` empty after:

- `TestFarmBar` (tier0): with `Inherited` and `MemoryCap` set to false in `farmBar`'s `RunFacts`, the rows "a call inside an enclosing run's slot stays local" and "a tier with a memory cap stays local" failed.
- `TestListenerDrainCause` (tier0): with `Provisioned` and `Anchor` swapped in `listenerDrainCause`, `AnAnchorToolchainTheListenerDidNotReadAtStart` and `NothingChanged` failed.
- `TestFarmListenAuthenticatesTheFarm` (tier1): with `facts.FarmEnabled` set to true in `runFarmListen`, the refusal naming `lym config gate --set farm.enabled=true` failed.
- `TestFarmListenerLifeCycle` (tier1): with `ListenSet` set to true in `run.go`'s `MayStartListener` call, both no-listener checks failed on a `listener.log` that existed.
- `TestFarmFlowsOnOneLiveFarm` (F6): a change of setup, not of an assertion; it passed under one local slot and is not red-checked.
- The unpaired and no-token refusal calls match `lym gate farm pair`, which both refusal texts hold, as the base's calls did; a miswired `ListenSet` there is not red-checked.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal: LOW, the figures table's "After, at the last commit" against the sentence that the figures predate the round's fixes. Fixed as proposed: the column names `fa1524166`, and the sentence says the round's fixes were not re-measured.
- fix-affected-set: no findings.

No fork returned without a report.

## Disputed

Nothing disputed.

## Deferred

- F1: see the frontmatter reason.
  The parent decides whether the non-farm rewrite becomes a task of its own, or the figures reached stand against the Goal's targets.

## Rulings

No ruling reached this round.

## Loosened checks

No commit of this round widens or removes an assertion: the restored rows and test return what the range had removed.
