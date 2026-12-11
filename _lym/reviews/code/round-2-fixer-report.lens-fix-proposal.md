```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the F8 proposal as carried out in `_lym/landing/summary.md`. F9 is a `decision` finding and was left alone.

**LOW** — `_lym/landing/summary.md`, `## Design decisions`: "they run inside tenter until the lym build changes, since their owners keep a live strand of the current build."
- **Summary:** the proposed bound is imprecise. A build change alone ends nothing, and a build change is not the only thing that ends the tented run.
- **Evidence:** replacement happens only when an owner next runs its ensure step (`ensureRunsStrand` in `internal/orchcli/runs.go`, `resolveStatusStrandAction` in `internal/loomcli/bootstrap.go`).
- That step also replaces a strand that is not live, or whose sidecar is missing or names another GUID (`statuspane.StrandCurrent`). So a strand whose pane died is replaced by a fresh one on the same build.
- An accurate form: "until their owners next find them dead or of another lym build". The ruling `arbiter-r1-7b10b5` ordered the build-change wording, as the review reports it, so the fixer may reasonably keep it.

I found no wrong case in the rest of the proposal: the signatures, the filter order, `SetRevival(rewrite)`, the control-character bullet and the test bullets.

No throwaway repository was created.

Tool calls:
- Read `internal/orchcli/runs.go` and grepped the strand replace and remove sites in `loomcli` and `orchcli`, because my context held only the `StrandCurrent` call line for the runs strand.
