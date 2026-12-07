# Re-measure internal/loomcli tier1 on a quiet machine

`loomcli-tier1-sp-followup-4f9a06` · Note · enhancement, loom, testkit

The tier1 measurements of internal/loomcli for this change ran at loads of 15 to 34, where the spread within each side was wider than the cut, so whether the package now meets its 15 s target is not shown.
Run `lym gate test --wait --no-carry --host local --tier 1 ./internal/loomcli -- -count=1 -v` twice at the base 239b08d26 and twice at the landed commit, back to back, at low load.
If the target is still missed, cut the remaining serial flows, the longest being TestParentPush_PlainRunsOnThePrime and the queued-Finalize flows.

The arbiter of run loomcli-tier1-speed left this work outside the run when it ruled finding F3 of round 1 at Code-Bouncer: Accept the measurements as they stand. The per-scenario cut from 7.3 s to 0.4-1.8 s is shown; the package-level figure against the 15 s target is left to a quiet-machine re-measure.
