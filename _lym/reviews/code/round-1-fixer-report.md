---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
---

## Changes

- F1, commit `79621aad6`: `moveLine` in `internal/gatecli/farmchoice.go` takes a `pinned bool`, and `placeTier` passes `e.placeOn == beamsetting.GateHostFarm`.
  A pinned move to the farm while the farm is up prints "moves its wait from this machine back to the farm <farm>, which is up again, since the call's host is farm".
  The farm-down line and the finish-comparing line are unchanged.
  No test added: the finding is not a coverage gap, and the one test asserting a move line asserts the farm-to-this-machine wording, which is untouched.
- F2, commit `084b80da7`: the `# Machine choice` section of `internal/gateslot/doc.go` states that a pinned run waits on its machine whatever the finishes,
  and that a run pinned to the farm while no farm is a candidate waits locally.
  The proposed single sentence ran past 120 characters, so it is two sentences.

`go build` of `./internal/gatecli ./internal/gateslot` and `go vet ./internal/gatecli` passed.
No gate test was run and no test was added or changed, so no red-check applies.

## Self-check

Every fork returned a report, and each reported no findings:

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
