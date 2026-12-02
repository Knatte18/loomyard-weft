```yaml
lens: fix-affected-set
outcome: reported
```

Lens: fix-affected-set. I reran the searches for F1, F2 and F3 and found one site the fix missed.

**F1 (`internal/weaverengine`)**
- No finding. The only writers of a batch record's `Status` are `record.go:98` (waiting), `run.go:450` (clear) and `run.go:855` (`rec.Status = result.Status`).
- `run.go:855` is the terminal-record path, so it overwrites `Status` as the review described.
- The only attempt-append site is `run.go:452`, so the clear covers every way a new attempt begins.
- The only site that handles a needs-parent verdict is `record.go:96-98`.

**F2 and F3: one missed site**
- [LOW] `docs/overview.md:898`. This is the `lym beam status` / dobby summary line. It still reads "the runs it drives with their state, stage, time in stage and last pass" and omits the batch lines.
  - It is the same fact, so the other sites the fix did cover (`docs/overview.md:1820` and `internal/beamcli/cli.go` help) no longer match it.
  - The line also lists the status output's contents, which now include the batch lines under a run at the implementer row.
- `internal/battencli/overview.go:672` (the batten `overview` help) is already updated, as the review says.

No other hits in `docs`, `internal` or `contracts`.

**Calls made**
1. `grep` over `internal/weaverengine` for `Attempts = append`, `verdictNeedsParent`, `.Status =` and `outcomeNeedsParent`. It checks F1's writer and attempt-append sites, which my context lacked.
2. `grep` over `docs`, `internal` and `contracts` for `last pass`. It finds every site that lists what a run line shows, for F2 and F3, which my context lacked.

No throwaway repositories created.
