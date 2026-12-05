---
dispositions:
  - id: F20
    disposition: fixed
---

## Changes

- F20 (a managed CPython's relocatability deferred to the operator): fixed with the review's option (a); option (b) needs a Python run that `shuttle.deny_python` refuses in this session.
  - I read the cost the review left unverified. The farm runs `gate.build` as the run's first command (`internal/gatecli/farmattempt.go:238-239`), and a non-zero exit ends the run (`internal/gaterun/attempt.go:80`).
    Only the lym prebuild becomes a refusal (`attempt.go:113`).
    `farmRerunCause` (`internal/gatecli/farmroute.go:422-438`) reruns a run with a verdict only after a shortage marker, a crash signal or a memory-guard stop.
    So the failure counts as a failed tier, not a run with no verdict, and nothing reruns it on this machine.
  - D6's Bound now states that cost, how the failure shows, and the settings that keep the tiers on this machine: `beam.gate_host: local` or a tier's `farm: false` for every call, and `--host local` for one call.
  - The Open risks bullet stays. It now says the design accepts the risk, that the tier1 farm test observes the fact, and how the operator can observe it sooner.
  - The tier1 farm acceptance row is unchanged.
  - Support log: added a Round 3 entry, and the ledger's "Open for the operator" line is now an auto-pick.
- Self-check fixes (see below):
  - D6's rerun-cause list now includes the memory-guard stop.
  - D8's farm bullet now names how this failure shows and which settings keep the tiers local.
  - Auto-mode assumptions now list the accepted risk.

## Self-check

- fix-consistency, LOW, Auto-mode assumptions missing the accepted risk: fixed.
- fix-consistency, LOW, D8 missing D6's new bound: fixed.
- fix-claims, LOW, the rerun-cause list leaves out the memory-guard stop: fixed.
- fix-way-forward, MEDIUM, and fix-proposal, LOW (merged), `--host local` reaches only one call: fixed. D6 names `beam.gate_host: local` and a tier's `farm: false` set from the prime.
- fix-way-forward, LOW, the failed tier does not point to the way forward: fixed. D6 says how the failure shows, and D8 has the hub doc state it.
- fix-proposal, MEDIUM, option (a) accepts a farm environment fault as a red verdict: deferred, see below.

## Disputed

## Deferred

- Self-check fix-proposal MEDIUM, a farm `gate.build` failure read as a red verdict.
  A copied CPython that does not run fails every python farm tier as a code failure, with no test run.
  On a full-auto `bug` run this is a false red.
  The alternative would change how the gate judges a farm build failure: a python attempt whose `gate.build` exits non-zero before any test would have no verdict and rerun once on this machine.
  That rule would need a D1 table column, since a Go compile error on the farm is a real verdict, plus a tier0 acceptance row.
  That changes the gate's verdict rules beyond this finding's fix, which the review limited to accepting or observing.
  To close it, the parent decides whether to add that rule, or to keep the accepted cost and have the operator observe the fact before a python farm runs.

## Rulings
