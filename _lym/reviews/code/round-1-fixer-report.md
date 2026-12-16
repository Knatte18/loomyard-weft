---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The proposed change returns a failed beam-chain read before asking the sandbox check, which would refuse a sandbox-permitted run over a read that does not decide its permission; the sandbox check is still asked, and the read error is returned only when that check fails too."
---

## Changes

- F1 (`a86df3514`): `tenderengine.Deps` has a `Shortname` field, filled by `tendercli.HubDeps` from the hub's Bolt shortname record.
  `isOrchStrand` in `internal/tenderengine/report.go` requires the strand's shortname to equal it,
  so another hub's orch falls through to the delegation check.
  The two facts the finding left unverified: `HubDeps` read the hub shortname nowhere it could reuse, so it now calls `fabricengine.ReadShortname`,
  and `orchCase` is the only reader of `isOrchStrand`.
  Added the foreign-orch row to the orch-case table in `internal/tenderengine/pause_test.go`.
  Red-checked at tier 0: with the shortname comparison replaced by `shortname != ""`,
  the row failed with `caller "own:b:orch" ... orch case = "ran-the-pause"; want "delegated-to-the-orch-watcher"`.
- F2 (`266f3c49a`), fixed differently: `refuseCaller` in `internal/tendercli/cli.go` records the chain read's error,
  and returns the refusal that carries it when the sandbox check errors.
  A permitting sandbox check still permits the call.
  The proposed early return was not made: `refuseCaller`'s contract is that a call outside the own reach passes when the sandbox check permits it,
  and the chain read of another hub's beam has no bearing on that.
  No test added, since the finding is not a coverage gap.
- Self-check follow-up (`d550be026`): the `# Callers` section of `internal/tendercli/doc.go` states which cause the refusal names when both checks fail.

Verification: `lym gate test --guards` passed for each commit, and `lym gate test --tier 1 ./internal/tendercli` passed on the F2 code.

## Self-check

- fix-code-correctness: no findings. Its note outside the lens on `internal/tendercli/doc.go` is the same point as the finding below.
- fix-code-consistency, LOW, `internal/tendercli/doc.go` left unchanged by F2: fixed.
- fix-proposal: no findings.

## Disputed

## Deferred

## Rulings
