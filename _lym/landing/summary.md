# Run Finalize's landing gate over the whole tree again

Finalize's landing gate runs tiers 1 and 2 over the whole tree at every landing, as it did before commit `5199821a0`.
That commit narrowed every tier to the packages the change reaches and their dependents,
and left the whole-tree run to the board-tidy upkeep.
What a change impacts is hard to know, so the last step before landing runs everything:
a failure the reach analysis misses must stop the landing, not surface later on main.

## What changes

- `internal/landingshed`: `gateAndFix` no longer runs the key's call with `--diff`.
  `narrowedGate` in the new `finalize_narrowing.go` narrows tier0 alone.
  It does so when a merge base was read before the merge-in, the key has scope all, and the change trusts narrowing.
  Tier0 then runs over the diff from that merge base, and every other tier runs whole.
  Every other pass runs the key's call as it is.
  `changeTrustsNarrowing` keeps its rules: no narrowing for a beam's landing, a high-risk change or an untrusted file.
- `internal/gatecli`, `internal/gatecore` and `internal/gateslot`: `lym gate test` takes `--tier0-base <rev>` for a `--gate` key of scope all.
  `tier0BaseScope` and `gatecore.Tier0BaseShares` run tier0 over the impacted set of the diff from the revision to the working tree.
  The guard step covers the tier0 guard tests outside that set.
  A derivation that falls back, a call with no tier0 or a hub under another scoper runs every tier whole.
  Explicit targets win over the flag, and a notice says so.
  `gateslot.Tier0BaseCall` replaces `gateslot.DiffCall`, and `verifytree.PassesOnTree` is gone.
  Only the landing gate stops passing `--diff`; the flag stays for its other callers.
- `internal/dobbyengine`, `internal/beamcli`, and the board-tidy upkeep fragments:
  the board-tidy agent's upkeep step runs one gate call again, `gateslot.UpkeepGateKey`.
  The whole-tree call of `gateslot.AdoptGateKey` and the list of calls added as a stand-in for the landing gate are dropped.
  `TidyPromptInput.UpkeepCalls` and `Deps.UpkeepCalls` return to `UpkeepCall`, and the stencil marker to `upkeep_call`.
- `pattern/PATTERN-gate-slot.md`, `pattern/PATTERN-test-speed.md`, the gate template, the package docs and the research notes
  describe a Finalize gate that runs whole, with tier0's narrowing only.

Work that landed after `5199821a0` stays.

## Design decisions

- Tier0 keeps the narrowing it had before `5199821a0`, since the break between two commits that each passed alone still reaches tier0 through the merge-in diff.
- An up-to-date merge no longer skips tier 1 and 2 over a diff, since no landing gate runs `--diff` now.
  The verify record's per-tree skip of a passed tree is unchanged.

## To check by hand

- Land one change through Finalize and confirm the gate runs tiers 1 and 2 whole and tier0 over the merge-in diff.
- Confirm the board-tidy prompt renders its upkeep step with the single call.
  The affected tests are `internal/dobbyengine/tidy_test.go`, `internal/gatecli/scopes_integration_test.go`
  and `internal/landingshed/verifygate_integration_test.go`; none of them was run for this description.

## Merge danger

**Door:** two-way
**Blast radius:** gate
