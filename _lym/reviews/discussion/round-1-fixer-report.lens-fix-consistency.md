```yaml
lens: fix-consistency
outcome: reported
```

Task: check that the fix's changed text agrees with its sibling text. No edits made.

1. **MEDIUM: D11, added point ("a rule that rests on other packages' types or reads lazily … stays in `internal/loomcli`").** It contradicts D6, which still moves such a rule.
   - D6 moves "the record-replace trailer reading left in `projectrecord.go`" into `internal/loomcore`. It now also moves the tier0 rows in `recordhistory_test.go`.
   - That rule takes another package's types: `recordHistoryFrom(rel string, trailers []fabriclayout.TrailerCommit, versions []fabriclayout.AnchoredFileVersion)` (`internal/loomcli/projectrecord.go:121`). Under D11's wording it would stay.
   - The exception needs a narrower test, such as a rule whose refusal text or lazy read belongs to another package.

2. **LOW: D3 and D11, the goto guards stay.** Three sibling statements are still unqualified:
   - Auto-mode assumptions: "Aim 1's \"rules into `internal/loomcore`\" covers the rules `internal/loomcli` decides".
   - Scope, In: "The rules `internal/loomcli`'s production code decides inline, moved into `internal/loomcore`."
   - The `PATTERN-loom-core` line under PATTERN changes: "a rule `loomcli` decides lives in `loomcore` as a function over facts the verb read".

   None of them mentions the exception D3 and D11 now state.

3. **LOW: D7 and its criterion, "A's template fold may change their registrations".** This is narrower than the new D2. D2 routes every `hubforge.Copy*` call through the helper, "the tier2 test files included", so A also changes the tier2 tests' copy calls (`smoke_test.go:114`, `smoke_driverstrand_test.go:190`, `integration_driverbootstrap_test.go:138`).

4. **LOW: D2, new Files line.** It omits `builderbudget_test.go` and `export_test.go`, while D1 says those two "are changed by A and G alone". The new list reads as complete, so the two statements disagree on A's files.

5. **LOW: D9, corrected Bound, against its twin in `support-log.md`.** Rejected alternatives still says "No tier1 verb reaches the wiring's seams; only `lym loom drive` with a live driver does, at tier2." The Bound now limits that claim to the landing, seam, drift and parent-lock deps, and puts the pusher deps behind `lym loom pusher`.

6. **LOW: D8, corrected read list, against its twin in `support-log.md`.** Turn 1 still says "the git reads it makes itself are history walks or revision lookups pinned in `cmd/lym/gitrepoboundary_test.go`". D8 now names `IsAncestor` alone and no revision lookup.

7. **LOW: D3, guard move dropped, against `_lym/discussion/relevant.md`.** That file still describes `finalizeguard.go` as "goto guard refusals that move into loomcore" and `settledguard.go` as "settled guard refusals that move into loomcore". It is outside the fixer's write surface, so it can only be named in the fixer-report.

Further tool calls: none. Throwaway repositories: none.
