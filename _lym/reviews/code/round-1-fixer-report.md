---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The row is in TestTentReach and resumes through Runner.Start, not StartSession, since the orch starts through Runner.Start. An orchcli test cannot drive a real Runner deterministically: the tenter seams are unexported in shuttleengine, so tenter lookup and the kernel check stay the host's own."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
---

## Changes

- F1: `TestTentReach` has the row `AResumeKeptOutsideTenterInThePrimeStartsUntented`.
  It resumes a recorded session in a prime checkout with tenting on and a tenter found, and asserts no check start and a run record with `OutsideTenter` true and `Tented` false.
  The commit message names that the orch's own half stays pinned by `TestStart_NoStrandLaunchesAndSpawnsWatcher`.
  Red-checked at tier 0 with `specConfined` ignoring `OutsideTenter`: the row failed on the check start and on the prime refusal.
- F2: `strandbroker.Spec` has `OutsideTenter` in its refused group, `specOf` copies it and `setRefusedFields` names it.
  The host-side mapping does not carry it.
  Added the `TestDecide` row `OutsideTenterRefused` and set the field in the refused-fields case of `TestClient_SpeaksTheBrokerVerbs`.
  Red-checked at tier 0: with the refusal entry removed the row failed with a nil refusal, and with the copy removed the client case failed on the sent request.
- F3: `strandKeptOutsideTenter` logs at Warn a lookup failure other than `ErrNoRunRecord`.
- F4: the revival paragraph of `internal/shuttleengine/doc.go` states the kept-outside exception.
- F5: `docs/overview.md` no longer names the orch's watcher among what a switch change moves, and `internal/orchengine/doc.go` says a kept-outside session is never restarted for the switch.

One `lym gate test --guards` call over `internal/shuttleengine`, `internal/strandbroker` and `internal/orchengine` passed with all five changes in the tree.
Their files are disjoint, so each finding was then committed on its own.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal: no findings.

## Disputed

## Deferred

## Rulings
