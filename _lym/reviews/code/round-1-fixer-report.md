---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
---

## Changes

- F1, commit 716afc924: `internal/gatecli/doc.go:520` now reads "A call whose `--host` names the farm prints one line for each tier run a rule keeps on this machine, naming the rule."
  It matches the print site at `run.go:613-616`.
  Line 521 is unchanged.
- F2, commit cfb312d1c: the `host` field comment at `internal/gatecli/cli.go:224` now says an empty value reads `beam.gate_host` in the hub's own worktree with the farm on, and places as auto elsewhere.
  It matches `run.go:198-199`.

- Gate repair: the F2 comment wrapped mid-sentence at a fixed column.
  It is now two lines, one sentence each: "host is the --host value: auto, local or farm."
  and "Empty reads beam.gate_host in the hub's own worktree with the farm on, and places as auto elsewhere."
  The wording is unchanged.

Both changes are comments only, so no test was added or changed and no red-check applies.
`go vet ./internal/gatecli` passes.

## Self-check

No fork returned a finding:

- fix-code-correctness, no findings.
- fix-consistency, no findings.
- fix-proposal, no findings.
- fix-affected-set, no findings.

The fix-code-correctness fork noted that "with the farm on" omits the `cfg.Farm.Listen != ""` condition at `run.go:198`.
It rated this no finding, the wording is the review's own, and it was left as it is.

## Disputed

None.

## Deferred

None.

## Rulings

None.
