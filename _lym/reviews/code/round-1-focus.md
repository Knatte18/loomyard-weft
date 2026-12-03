---
round: 1
focus:
  - "internal/gatecli/farmroute.go `farmBar`: does the case chain bar a run in exactly the cases the old `farmRoute` boolean did, with no run newly sent to the farm or newly kept local, including the vstest results and invocation-count conditions and the `NoFarm` override by `--host farm`?"
  - "internal/gatecli/run.go `runGreenAware` and `asksForFarm`: is the line printed once per tier run kept local, only when the call's `--host` or `beam.gate_host` names the farm, and never for auto or local calls or for runs that do reach the farm?"
  - "Where else `farmRoute` was or is called (placement, listener start, dry-run or other paths): does any caller still rely on the removed name or skip the reason, and does the farm-local decision stay identical on every path?"
  - "Reason texts in `farmBar`: does each name the rule that actually applies and cite the real gate.yaml key through `tierKeyName` and `keyName`, and does the shared_build case, the case the board entry reports, say why the run stays local?"
  - "internal/gatecli/farmroute_test.go and keynames.go: do the reworked tests keep every assertion the old routing test held, with no loosened check, and do they stay few and broad rather than one per bar?"
  - "internal/gatecli/doc.go: does the added prose match what the code prints, and does the diff meet the repository's constraints document and any docs it names for a gate behavior change?"
  - "Commit message trailers: does the `Root-Cause:` trailer name the defect the diff removes, and does the diff meet what the board entry asks, which is to refuse or at least print that the run stays local and why?"
---

Seed focus for round 1 only; the answer key is the board entry under `## Goal`, whose other sections are empty.
