# Landing and darn-write gate stop runs on CPU cost baseline findings that look like host noise

`landing-cpu-baseline-noise-stops` · Task · bug, gate, landing, dobby, farm

Depends on: [`stall-watch-open-concerns`](design-stall-watch-open-concerns.md), [`board-triage-start-verb`](design-board-triage-start-verb.md), [`run-relay-split`](design-run-relay-split.md), [`autonomy-board-module`](design-autonomy-board-module.md), [`raddle-approval-twice-to-orch`](design-raddle-approval-twice-to-orch.md), [`account-cap-after-quota-reset`](design-account-cap-after-quota-reset.md), [`guards-refused-scoper-none`](design-guards-refused-scoper-none.md), [`gate-package-rat-followup-6a6f0c`](design-gate-package-rat-followup-6a6f0c.md), [`hubforge-batten-beam-board-fab`](design-hubforge-batten-beam-board-fab.md), [`scoper-none-silent-nested-module`](design-scoper-none-silent-nested-module.md), [`gates-skip-guards-and-new-tests`](design-gates-skip-guards-and-new-tests.md), [`weave-batch-skew-misclassed`](design-weave-batch-skew-misclassed.md), [`loomcli-core-landing-wiring`](design-loomcli-core-landing-wiring.md), [`gate-place-ignores-host-load`](design-gate-place-ignores-host-load.md), [`farm-vcs-stamp-cost-split`](design-farm-vcs-stamp-cost-split.md)

Imported from [issue #492](https://github.com/Knatte18/loomyard/issues/492), with [issue #493](https://github.com/Knatte18/loomyard/issues/493) folded in.

## What happened

Several runs stopped `blocked` (anomaly `escalation-to-human`) at `Darn-Write` or `Finalize` because the only gate failures were test packages "over their time budget or their cost baseline".
Four of the five runs that hit this stop did so on a CPU-seconds cost baseline, and the budget findings show small margins on a shared host:

```
budget finding: tier1 github.com/Knatte18/loomyard/internal/boardcli rose past its cost baseline on neve: CPU seconds 3.5 over a baseline of 2.3 and 3.5 allowed
budget finding: tier1 github.com/Knatte18/loomyard/internal/tenting rose past its cost baseline on neve: CPU seconds 6.7 over a baseline of 3.8 and 5.7 allowed
budget finding: tier1 github.com/Knatte18/loomyard/internal/testkit/envkit rose past its cost baseline on neve: CPU seconds 3.1 over a baseline of 1.8 and 2.8 allowed
```

The same gate run also showed wall-time noise on another package, which the gate tolerated through a re-run:

```
gate test: budget notice: tier1 github.com/Knatte18/loomyard/internal/loomcli took 85.5s on neve, over its budget of 60s, the default, and 40.9s on neve in its re-run, within it, so it passes
```

Further observations:

- `run-machinery-core`: `Darn-Write` stopped on `tenting` and `envkit`, was resumed and finished, and `Finalize` then stopped again on the same two packages, "after merging parent branch \"main\"", with no rerun.
- `tented-stuck-writer-no-revive`: `Finalize` stopped on `internal/tendercli` three times (`verify-6.log`, `verify-10.log`, `verify-15.log`); the history shows a `Darn-Write` goto between the second and third stop, and the third stop named the same package.
- `farm-skipped-tests-run-local`: `Finalize` stopped on `internal/gatecli` with the same landing-stop text.
- `intake-trusted-logins`: the finding `CPU seconds 3.5 over a baseline of 2.3 and 3.5 allowed` reads as over the allowance although the two figures print equal.

From issue #493:

- The farm-release-swap-back agent wrote: "two budget findings (`cmd/lym`, `internal/gatecli`) failed runs whose tests all passed, on packages where the round changed a list entry and a comment."
- Finalize halted twice after merging the parent branch, naming packages far from any one change:
  `internal/beamcli`, `internal/boardengine`, `internal/hubgeom`, `internal/loomcli`, `internal/orchcli`, `internal/reedcli`, `internal/viewcli` in one run,
  and `internal/loomrecipe`, `internal/shuttleparity`, `internal/tendercli`, `internal/tenting` in another.
- Wall-time findings stay over on a re-run by a few seconds: "internal/battencli took 66.3s on septim and 60.9s on septim in its re-run, over its budget of 60s".
- Process-count baselines fire too: `internal/testkit/lymbin` "processes 20 over a baseline of 8 and 10 allowed" on the farm, `internal/dotgit` "processes 63 over a baseline of 36" on neve.
- The way forward the stop names, "cut its tests to fewer, broader ones", cannot fix a package the run never changed.

## Why it is abnormal

A cost baseline measured in CPU seconds on a host that runs several runs and gates at once is noisy: the same package passed in one gate run (`boardcli` took 4.3s wall) and was named over its baseline in another, and the one wall-time overrun that was re-run fell to under half.
The landing gate stops without a rerun, so one noisy reading hides a real answer and sends the run to a human.
The finding line also prints figures that look equal (`3.5 over ... 3.5 allowed`), which hides how large the overrun is; the printed precision is too coarse to tell a real rise from noise.
A run whose `Finalize` stops on the same package repeatedly after being sent back is not cleared by the way forward the stop names.
A landing gate that stops a finished run over packages the run did not touch costs whole rounds.

## What to do

- Re-run a package that is over its CPU cost baseline once, as the wall-time budget already does, before a landing stop is declared; stop only when the re-run is also over.
- At the landing gate, a time or cost finding on a package with no changed file in the run's diff is a notice, never a stop.
- Print the cost finding with enough precision that the measured and allowed figures differ when the finding fires, and name the margin.
- Make the landing stop after a parent merge say whether the package's tests changed in the run, so the operator can tell a real rise from host load.
- Consider a tolerance or a median over several samples for the CPU cost baseline.

provenance: farm-skipped-tests-run-local/loom-halt.md, intake-trusted-logins/loom-halt.md, run-machinery-core/loom-halt.md, run-machinery-core/loom-halt-2.md, tented-stuck-writer-no-revive/loom-halt.md, tented-stuck-writer-no-revive/loom-halt-2.md, tented-stuck-writer-no-revive/loom-halt-3.md, farm-release-swap-back/burler-code-r1.md, tmuxkit-closure-cut/loom-halt.md, tmuxkit-closure-cut/loom-halt-2.md, tmuxkit-closure-cut/loom-halt-3.md, dobby-pass-wave-cpu/loom-halt.md, git-lookups-in-process/loom-halt.md, autonomy-two-levels/loom-halt.md
