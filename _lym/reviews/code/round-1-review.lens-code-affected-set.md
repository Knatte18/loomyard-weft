```yaml
lens: code-affected-set
outcome: reported
```

Task: own the code-affected-set lens, covering everything outside the diff's own lines that its changes force.

**Per change: the affected set I found, and whether the diff covers it**

1. `AccountKeeper.RecordStatusLine` signature changed to take a `StatusLineCall`.
   - Its one caller, `internal/claudecli/cli.go:236`, is covered.
   - Its one implementer is claudeengine; codexengine does not implement it. Covered.
   - The engine tests that call it (`accountverbs_test.go`, `machineusage_test.go`, `sessionledger_test.go`) are covered.
2. The status line command gains `--kind`, `--model`, `--launch`, `--activity` and `refreshInterval`.
   - The flags in `claudecli/cli.go` are covered.
   - The doc in `claudecli/doc.go` is covered.
   - The engine doc in `claudeengine/doc.go:163-178` is covered, but see F1.
   - `docs/reference/claude-accounts.md` is covered.
   - `accountenv_test.go` and `command_test.go` are covered.
   - The kind wording in all of these is wrong: see F1.
3. Usage records move machine-wide, and `lym claude statusline` now runs outside a hub.
   - `lymdirs/dirs.go` and `lymdirs/doc.go` are covered.
   - `claudeengine/doc.go:88-97` and `accountstore.go` file header are covered.
   - `docs/reference/claude-accounts.md:151-153` and `:182` are covered.
   - The `StatuslineRefusesOutsideAHub` row is removed from `claudecli/cli_test.go`. Covered.
   - `fabriclayout.ClaudeAccountsDir`'s doc is **not covered**: see F2.
4. The test seam `registryDir` is renamed to `stateDir`. No reference to the old seam is left in claudeengine; the other `registryDir` hits (resume, prober, creelcli, reedcli) are unrelated symbols. Covered.
5. `readUsage` is no longer called by production code.
   - Its only callers left are in `claudeengine/accountstore_test.go:59,80,105`. It is not deleted: see F3.
6. New lymdirs names (`ClaudeLedgerFileName`, `ClaudeSamplesDirName`) are used only through lymdirs in `sessionledger.go:83,88`. Covered.
7. The declared PATTERN change (`PATTERN-lym-files`) has landed.
   - The `PATTERN.md` line matches the declared text exactly.
   - The headline of `pattern/PATTERN-lym-files.md` matches.
   - The new "Machine-wide state" section is added. Covered.
8. Commit messages and departures: the range has no `Pattern-Departure:` trailer and needs none for the set above.
9. The new `hubregistry` import in claudeengine stays inside the fabric and provider-seam rules: hubregistry imports areaengine, fabricengine, fabriclayout, lymdirs and state, and no engine. Covered.

**Findings**

- **F1 — MEDIUM, consistency.**
  - Locations: `internal/shuttleengine/accountkeeper.go` (`StatusLineCall.Kind` doc), `internal/shuttleengine/claudeengine/doc.go:167`, `internal/shuttleengine/claudeengine/sessionledger.go` (`ledgerEntry.Kind` doc), the `--kind` flag help in `internal/claudecli/cli.go`, and `docs/reference/claude-accounts.md`. The change description makes the same claim ("the spec's role, which is a run's row name").
  - Summary: every doc and help text says the kind is "a run's row name", but the code records `spec.Role`. That is the strand's role segment, not the recipe row name.
  - Evidence: `internal/seatengine/table.go:68-73`, where `SeatRole` returns `prefix + "-" + seat`; and `internal/darnengine/spec.go:39`, where `darnRole = "darn"`. A Darn-Write producer therefore records a strand role such as `darn`, not `Darn-Write`.
  - Whether the code or the docs should change is the code-scope or correctness lens's call. From this lens, the docs claim a behaviour the code does not have.
- **F2 — LOW, consistency.**
  - Location: `internal/fabriclayout/hubpaths.go:109`.
  - Summary: the doc of `ClaudeAccountsDir` still says the directory "holds the Claude account file and usage records". Usage records now live in the machine-wide directory; only an older build's per-hub records stay here. `lymdirs/dirs.go` got this update in the diff, but this doc did not.
  - Evidence: `internal/fabriclayout/hubpaths.go:109-110`, against the updated `lymdirs.ClaudeAccountsDirName` doc in the diff (`dirs.go`: "the per-hub usage records an older build wrote").
- **F3 — BLOCKING, design.**
  - Location: `internal/shuttleengine/claudeengine/accountstore.go:111` (`readUsage`).
  - Summary: the diff replaces every production caller with `accountUsage`, so `readUsage` is now called only from `accountstore_test.go`. That breaks `PATTERN-test-only-code`: a function only tests call must not sit in a production file. It should be deleted, or moved to a `_test.go` file.
  - Evidence: the grep shows callers only at `accountstore_test.go:59,80,105`. The `shedadapters` hits are a different, test-local `readUsage`. The rule is in `pattern/PATTERN-test-only-code.md` ("Every function of a production file is reachable from a `main` package").

**Tool calls**

1. Grepped for callers and implementers of `RecordStatusLine`, leftover `registryDir`, docs naming the usage path or the statusline verb, users of the new lymdirs names, and importers of `hubregistry`. My context lacked the set beyond the diff.
2. Read the `fabriclayout.ClaudeAccountsDir` doc, the claudeengine registry and operator docs, mentions in `claude-accounts.md`, the statusline rows in `claudecli/cli_test.go`, the seam enforcement imports and hubregistry's imports. I needed the text of these affected members.
3. Grepped `pattern/PATTERN-tolerant-records.md`, `PATTERN-sole-parsers.md` and `PATTERN-run-records.md` for any rule listing Claude account or ledger records. Those background files were not in my context.

I created no throwaway repository.
