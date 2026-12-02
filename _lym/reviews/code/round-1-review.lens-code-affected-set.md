```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change the diff makes, I looked for every caller, test, doc, spec, stencil and rule document that reads or describes it.

**Affected set per change**

- **`DefaultUpdateEvery` removed** (`internal/farmserve/update.go`). A repo-wide grep outside `.lym`, `.scratch`, `_lym` and `.git` finds no reference left. The specs under `_bolt/_lym/specs` hold none either. Covered.
- **`Options.UpdateEvery` and its default removed** (`internal/farmserve/serve.go`). The only users were the two test literals in `update_test.go` (old lines 67 and 172), and the diff changes both. Nothing in `cmd/` sets the field. Covered.
- **`updateRefusal` removed.** Its only caller was `begin`, which the diff changes, and its only test was `TestUpdateRefusal`, which becomes `TestBeginRefusesOnlyTheBuildsTheFarmRefusedForGood`. No other reference is left. Covered.
- **`updateRecord.Swapped` and the `"swapped"` key removed; `swap` stops writing it.**
  - The record is read through `state.ReadJSON`, and `readJSONUnlocked` at `internal/state/state.go:139` uses a plain `json.Unmarshal`. An old record that still carries `swapped` therefore reads fine, which bears out the summary's claim.
  - Under `pattern/PATTERN-tolerant-records.md`, a rewrite through `internal/state` keeps keys its type does not know. So a stale `swapped` key stays in an existing record. Nothing in the new binary reads it, and the rule asks for exactly this. No finding.
  - The `Swapped` hits a grep still finds (`update.go:359` and `serve.go:201/214/220/246`) are the unrelated `Options.Swapped` restart flag. They are correct.
  - Covered.
- **`begin` no longer calls `c.closeAt` for a refusal that lifts at a time.** `closeAt` (`connection.go:180`) still has two callers: the retry path in `begin` at `update.go:212` and the path in `await` at `update.go:312`. It is not left unused. Its doc comment names no gap. Covered.
- **`Options.Now` loses its gap-refusal use.** It is still read by `retryClause` (`update.go:136`), the scheduler, the installer and the dialer (`serve.go:155/319/322`, `dial.go:123/148`). It is not left unused. Covered.
- **Refusal message "takes at most one per …" removed.** Its only reader was the integration test's `WaitState` at old line 284, which the diff replaces. Grepping `at most one per`, `10m0s`, `keeps its build for now` and `last swap` finds nothing left. Covered.
- **Package doc, Update section** (`internal/farmserve/doc.go`). The lines about the gap and the swap time are gone, and the new line says the farm takes one update at a time with no gap. The rest of the section, at `doc.go:39-63` (read whole), names no gap. Covered.
- **Rule documents.** `PATTERN-gate-farm` and its background file name neither the update gap nor the update record, so neither needs a change. This round's directive declares no PATTERN changes. The diff touches no stencil. Covered.
- **Docs and specs.** The grep for update gap or bound, ten minutes per update, swap time and `refused_builds` across `.md`, `.go`, `.yaml` and `.tmpl` files finds only the record's own tag at `update.go:61`. Covered.
- **Commit messages and departures.** The two commits in range, `ff363680a` and `82426f4f0`, carry no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and none is required: the record asks for a feature change, not a bug fix. Both messages agree with the diff. Covered.
- **Test helpers `addressBelowEphemeralPorts` and `lowPortsHandedOut`.** The helper has two callers, at lines 248 and 368 of `update_integration_linux_test.go`. Its doc comment states the new skip rule. Covered.

**Findings:** none.

I created no throwaway repository.

**Tool calls**
1. Grepped docs, Go, YAML and template files for gap leftovers, printed `doc.go:30-70`, and grepped the `_bolt` specs. The manifest's grep did not cover the wording in docs or the specs outside this worktree.
2. Printed `state.go:127-160` and grepped `internal/state` for `DisallowUnknownFields`. The manifest showed `ReadJSON` but not the decoder behind it, which the summary's claim that the old key is ignored depends on.
3. Read `pattern/PATTERN-tolerant-records.md`. I needed it to know whether a rewrite keeps the stale `swapped` key, and the manifest did not hold it.
