```yaml
lens: fix-affected-set
outcome: reported
```

fix-affected-set: I reran each set-based finding's search to check the fix covers every member.

Unchecked: none. F2, F3 and F5 each name a single site, so they have no set to rerun.

- **F1** (read-only or writes-nothing claims on verbs that call `reportengine.Open`, plus the gate report's fixer tally). No such claim remains on those verbs.
  - The only "read-only"/"writes nothing" texts left are on `lym report replies` (`internal/reportcli/replies.go:44` and its entry in `docs/overview.md:336`). `replies` never calls `Open`, so both are true.
  - `internal/reportengine/landed.go:263` limits its claim to the extract directory, so it holds.
  - The other two `Open` callers, `retrocli` and `beamcli/dobbydeps.go`, carry no such claim, and neither does the doc of `Open` in `internal/reportengine/source.go:59`.
- **F4** (texts that list the readers of origin's archive tags). `pattern/PATTERN-pair-remote.md:174` now names the reader group. No other pattern, doc or Go comment lists those readers by verb.

no findings

Tool calls:
1. grep for read-only/writes-nothing claims across the report packages, gate report, retro, docs and patterns: to rerun F1's search beyond the files the review listed.
2. grep for texts naming the readers of origin's archive tags: to rerun F4's search.
3. grep of `reportengine/source.go`, `beamcli/dobbydeps.go` and `retrocli`: these `Open` sites were outside my context, and I checked them for write claims.

I created no throwaway repositories.
