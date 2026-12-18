# Gate budget findings fail runs whose tests all pass, on packages the change barely touches

`gate-budget-findings-fail-runs` · Note · bug, gate, landing, farm

Imported from [issue #493](https://github.com/Knatte18/loomyard/issues/493).

What happened: several runs halted or lost rounds on `lym gate test` budget findings although every test passed.
The farm-release-swap-back agent wrote: "two budget findings (`cmd/lym`, `internal/gatecli`) failed runs whose tests all passed, on packages where the round changed a list entry and a comment." It also wrote "Gate waits dominated the round: slots were held by other worktrees' tier2 runs".
Finalize halted twice with landing-gate stops after merging the parent branch, naming packages far from any one change: "landing stop: landing gate's only failures are test packages over their time budget or their cost baseline" listing `internal/beamcli`, `internal/boardengine`, `internal/hubgeom`, `internal/loomcli`, `internal/orchcli`, `internal/reedcli`, `internal/viewcli` in one run, and `internal/loomrecipe`, `internal/shuttleparity`, `internal/tendercli`, `internal/tenting` in another.
Budget findings show timings that differ between a run and its re-run on one host: "internal/battencli took 66.3s on septim and 60.9s on septim in its re-run, over its budget of 60s", and in another run "took 69.0s on septim and 63.8s on septim in its re-run".
The cost baseline for `internal/testkit/lymbin` was reported as "processes 20 over a baseline of 8 and 10 allowed" on a farm host, while `internal/dotgit` was "processes 63 over a baseline of 36" on host neve.

Why abnormal: wall-time budgets of 60s are breached by margins of a few seconds that move between runs, so the verdict looks load-dependent (farm slots shared with other worktrees' tier2 runs), not a property of the change.
A landing gate that has to send a finished run back, or stop it for a human, over packages the run did not touch costs whole rounds.
The way forward text ("cut its tests to fewer, broader ones") cannot fix a package the run never changed.

What to do: decide whether a time budget finding should count when the re-run differs from the first run by load noise, or when the package has no changed file in the run's diff; consider measuring CPU or user seconds instead of wall time, or exempting unchanged packages at the landing gate.

Provenance: farm-release-swap-back/burler-code-r1.md, tmuxkit-closure-cut/loom-halt.md, tmuxkit-closure-cut/loom-halt-2.md, tmuxkit-closure-cut/loom-halt-3.md, dobby-pass-wave-cpu/loom-halt.md, git-lookups-in-process/loom-halt.md, autonomy-two-levels/loom-halt.md