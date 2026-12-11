---
dispositions:
  - id: F9
    disposition: fixed-differently
    reason: "The signature change, the Inside field and the docs are as proposed. The Inside set comes from the name list the farm path already uses, plus the slot, so it also carries the prebuilt binary's variable, which the proposed concatenation left out. The test is in gatecli, not gaterun, since a gaterun row would pass with the gate's wiring missing."
  - id: F10
    disposition: fixed-differently
    reason: "The proposed Confinement.Check runs an empty line, and tenter makes no check of what the working directory is granted (tenter/cli/command.go, runTenter), so it would pass without the grant. The check start instead lists the checkout and writes beside it."
  - id: F11
    disposition: fixed
---

## Changes

All three findings share files, so they went into one commit. A second commit holds the self-check fixes.

- **F9:** `gaterun.NewShellChild` takes the entries to set inside tenter, and `gaterun.Command` has an `Inside` field. The tier command, the build step and red-first's build in the worktree pass `confinedEnv(...)`. `gateSetEnvNames` now takes the hub env entries and the command's own env, so the farm and local paths share it. A narrowed step uses its own tier's env. The `NewShellChild` callers are the three the review listed (grep over `internal/`). Docs updated in `gaterun`, `gatecli` and `shuttleengine`, including the sentences that said the process cap sees no confined process.
- **F10:** new `tenting.Confinement.CheckLine`, which `Check` now calls. `checkoutReachRefusal` runs `ls . >/dev/null && : >../probe` inside tenter from the base's checkout and refuses on failure.
- **F11:** the ruled sentence is in the `CodeRunConfinement` doc comment and in `internal/shuttleengine/doc.go`. Nothing is refused.

**Red check:** `TestConfinedShellsGetTheGatesVariables` (new, tier0) failed with `confinedEnv` returning nil, on both paths: `runTier() inside tenter exit = 1` and `runBuild() inside tenter = not ok`. The break was restored and the tree was clean.

**Gates:** tier0 passed on `gatecli`, `gaterun`, `tenting` and `shuttleengine`. Tier1 passed on `gatecli`, `gaterun` and `tenting`, with one test skipped because `node` is not on PATH.

**Not covered:** no test drives the F10 refusal, and the probe has not been run against a real tenter.

**Seen, not changed:** the self-check noted that the Go overlay red-first (`internal/gatecli/redfirst.go`) also puts files the confined `go test` reads under lym's temp root, with no check start. No finding covers it.

## Self-check

- fix-code-consistency, MEDIUM, the .NET base checkout had no check start: fixed.
- fix-code-correctness, LOW, the F10 way forward named a hub policy in a plain worktree: fixed.
- fix-code-consistency, LOW, `gaterun` and `gatecli` docs promised namespace cleanup unconditionally: fixed.
- fix-proposal, LOW, the same two sentences: fixed, with the one above.
- fix-code-consistency, LOW, the exit list of `checkoutRedFirstCall.run` was stale: fixed.

## Disputed

None.

## Deferred

None.

## Rulings

None reached this round. F11 carries out the earlier ruling the review cites.
