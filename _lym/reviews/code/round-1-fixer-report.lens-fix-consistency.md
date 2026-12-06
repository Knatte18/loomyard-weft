Lens fix-consistency: check that the F1–F5 change set still agrees with its surroundings.

**Findings**

1. **LOW — `_lym/landing/summary.md`, Measurements table and the line after it.**
   - The "after" tier1 rows are taken at `3f2519be7`, whose copies carried the build stamp. F1 removed the stamp, so the final tree is not the one measured.
   - The unstamped copies run the config reconcile walk on each first verb, so the final tier1 timing differs from what the table reports. The summary's "no speed-up, 10 s target not met" conclusion rests on the stamped figures.
   - The summary does not say the tables predate the F1 change, and the tier0 rows have the same gap (`00a926db4`, before the added counting row).
   - Evidence: summary lines 52–61, and `git log` shows `d77b11053` after `3f2519be7`.
   - A one-line note that the after figures were taken before F1 and F3 would close it, or the figures need a re-measure. Only the parent can make that call.

2. **No other stale references found.** The grep over `internal/battencli` and the summary shows:
   - No remaining mention of `stampRunningBuild`, the old test name `TestHubSlots_LeavesOutARunThatHoldsNoSlot`, or "one template" / "builds no other".
   - The summary's Stamped-copies bullet and the stamp design decision are gone, and the `TestHubSlots` test name in the summary matches the code.
   - The inline stamp in `lifecycle_integration_test.go:254` is base code and the review asked to leave it.
   - `copyHub` and `copyRegistered` stay as thin forwarders, which the review allowed. Their ~45 call sites still compile, and `go vet` and the tier1 run were green.

**Tool calls:** one `grep -rniE` over `internal/battencli` and the summary, to find leftover references to the stamp, the old test name and the single-template claim. My context did not hold the rest of the package.
