```yaml
lens: fix-consistency
outcome: reported
```

Lens: fix-consistency. I checked whether the changed decision-record text still agrees with its siblings, criteria and cross-references.

**Finding 1 (LOW).** D4's time-base bound contradicts the sentence the fix rewrote just above it.
- **Changed text:** D4 now reads "Each replayed hook, the events recording command and the edit-record verb alike, takes its stamp time from the replay clock … so hook stamps, edit-record stamps and the runner's clock share one time base."
- **Stale sibling:** the bound right below it was not touched and still reads "Bound: that time base covers hook stamps alone; transcript timestamps stay as recorded".
- **Evidence:** "alone" now leaves out the edit-record stamps the rewritten sentence adds. The bound should say the time base covers hook and edit-record stamps alone.

These checked out:
- **Scratch root narrowed to output files.** The bound "an agent write under `.lym/` outside those output files is neither recorded nor refused" matches where the landing scratch directory lives. `internal/loomcli/landingdeps.go:128` sets `ScratchDir: loomengine.LoomScratchDir(l)`, which is under `.lym/loom`. So a scratch file other than the output files doesn't fall under the "a path outside the bound roots" refusal.
- **D2 changes and their twins.** The worktree-write kind, the D2 `tier0` criterion ("lym's writes under `.lym/` are no refusal"), the D3 capture-step sequence number and D4's hook ordering all agree with each other.
- **D3 stamp seam.** The Scope Out line and the D3 `tier0` criterion both carry the `Claude.RecordEdit` change. D3's bound sentence about the edit-loop watch is now true.
- **D6 and D7.** The `Finalize` row, the cap fit and the kit-built fixer change agree with D7's fix-review rows ("touches a test file, so it is past the caps") and with D6's `fix-review-rejected` description ("deletes a test's assertion").

Tool calls:
- I grepped for `ScratchDir:` assignments. My context lacked where the landing scratch directory is rooted, which decides whether the narrowed scratch root conflicts with the outside-bound-roots refusal.
