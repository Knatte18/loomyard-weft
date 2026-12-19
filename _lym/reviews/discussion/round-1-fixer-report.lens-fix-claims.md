```yaml
lens: fix-claims
outcome: reported
```

fix-claims lens: checking that each sentence the fix added or rewrote holds against the code at HEAD.

no findings

The claims I checked against HEAD:
- **D2, Bouncer:** `LiveRed` and `Bounces` are seams of the Bouncer (`internal/shedadapters/bouncer.go:157`, `:261`). `retireContinue` archives the escalation record through `archiveStaleOutputs`, with `escalationPath` first in its list (`bouncer.go:1351-1352`). That is what the "read after the continue is retired at the hard cap" sentence relies on.
- **D2 bound:** `cmd/lym/daemonwakeups_test.go`'s wait-file list names `internal/sheddriver/drive.go` and `internal/shedverbs/loopwait.go`, `loop.go` and `status.go`.
- **D4, `sheddriver`:** `drive.go` treats the seams below the required ones as optional groups (`internal/sheddriver/drive.go:5`, `:48`). `pattern/PATTERN-shed-driver.md:45` states that a nil group only removes rows or agents from the rule table.
- **D4, `loomshed`:** the hold and held-tree red-first tests are `internal/loomshed/redfirstgate_test.go:310` and `:349`. The per-label test is `:18`, at `tier1`.
- **D6:** `shedrecipe`'s only `tier1` tests are its two `entries_*_integration_test.go` files.
- **D7:**
  - `internal/gatecli/report.go:328-331` keeps the newest row per package and tier, with `Measured: record.Start`.
  - In `internal/gatecli/counters.go`, `observePackage` marks a `(cached)` package as having no binary, and `observeBudget`'s doc says such a package stays unmeasured.
  - `checkCosts` in `internal/gatecli/ratchet.go` writes costs only for packages that are measured, not failed and costed (`ratchet.go:223-233`).
  - `reportCarried` in `internal/gatecli/run.go` builds a record with no `PackageCosts`.

Further tool calls:
1. A grep of `bouncer.go`, the `drive.go` `Deps`/groups text and `PATTERN-shed-driver.md`, for the `Bounces`/`LiveRed` seams, `retireContinue`'s archive list and the nil-group rule, none of which my context showed.
2. A grep for `cfg.Bounces` call sites and the `Deps` struct, to confirm the seam is called in production and that `Deps` has optional groups.

I created no throwaway repositories.
