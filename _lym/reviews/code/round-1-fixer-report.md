---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Steps 5 and 10 wait on the outcome as proposed, but step 5 always polls the recorded result rather than only when the call names `lym shuttle join`; a recorded result ends the poll at once, so one path covers both cases."
  - id: F2
    disposition: fixed-differently
    reason: "No read-only `lym config` view prints a scalar key's template comment (`--resolved` replaces it, internal/yamlengine/layers.go:682), so the bullet reads the comment only where the reviewer can read it, and its finding names a check or a stated limit."
  - id: F3
    disposition: fixed
---

# Code-Review round 1 — fixer report

## What changed

- **F1** (`internal/creelcli/smoke_broker_test.go`, commit `b59298f5a`):
  step 5 polls `strandbroker.ReadRunResult` for up to `smokePaneWindow`,
  and step 10 polls the caller's listing for the live second child over the same window.
  The sibling-pane check moved after the step 10 poll, so it still runs after the host runner's start.
  The commit carries a `Loosened-Check:` trailer for the two waits.
- **F2** (`contracts/stencils/loom/loom-rubric-plan-review.md`, commit `123be2f3f` and the commit after it):
  the bullet covers a `lym` key whose validating code is not in the repository.
  The change description's bullet on the rubric says the same.
- **F3** (`_lym/landing/summary.md`): the blast radius is `agents`.
- The change description's note that the run time was not measured was false after this round, so it now gives the measured time.

## Test evidence

- The farm skips `TestSmokeTentedCallerReachesReedOnlyThroughTheBroker` at `approveTenter`,
  since it cannot write tenter's approval store.
  It was run with `lym gate test --host local --tier 2`, and it passed.
- The reviewer's unverified timing holds on this host: the test passed with the 5-second cap.
- The package ran 73.3s, over its 60s tier2 budget; the gate printed a budget notice, not a failure.
- Red-check of step 5: with `brokerOutcomeFailed` in `internal/loomcli/brokerrun.go` set to `"broken"`,
  the test ran and failed with `outcome "broken" (<nil>); want "loom-step" and failed`.
- Red-check of step 10: with the listing's `Starter` in `internal/strandbroker/client.go` set empty,
  the same run failed with `the caller's listing holds no live child of the second start`.
- Both breaks were restored, and `git diff` then held only the intended changes.
- tier0 passed for `internal/creelcli` and `contracts/stencils`; the comment lint and the description validator passed.

## Self-check

- fix-code-correctness, MEDIUM, template comment unreadable on a hub without lym's code: fixed differently (see F2).
- fix-code-consistency, MEDIUM, the same: fixed differently, merged with the above.
- fix-code-consistency, LOW, the bullet's finding sentence names only a check: fixed.
- fix-proposal, MEDIUM, template comment unreadable: fixed differently, merged with the first.
- fix-proposal, LOW, the clause's placement broke the surrounding sentences: fixed.

## Disputed

## Deferred

- No finding is deferred.
  One limit remains under F2: on a hub without lym's code, where no config file carries the comment,
  the reviewer cannot read the floor of `claude.keep_warm_cap`.
  Closing it needs `lym config <module> --resolved` to keep a scalar key's template comment beside its layer note,
  a CLI behaviour change that no finding of this review asks for.

## Rulings
