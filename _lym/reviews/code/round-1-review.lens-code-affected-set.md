```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens, covering what the diff's changes force outside the lines it touches.

**Per change, the set found and whether it is covered:**

1. `boardengine.RewriteRunSettings` renamed to `RewriteEntrySettings`, with the new `EntrySettings` type. The set is the caller `internal/hubreconcile/walk.go:499`, `internal/boardengine/doc.go:86` and the runsettings.go file header. Covered: no reference to the old name is left in Go or Markdown outside `_lym`.
2. `dobbyengine.RenameWorktreeValues` signature, which now takes `letters` and returns `held`. The set is the caller `walk.go:439`, `reinterpret_test.go:894`, `dobbyengine/doc.go:371-372` and the function's doc comment. Covered.
3. New `RenameEntryAccount`, `RenamedAccountLetters` and `AccountLetterList`. The set is the callers in `walk.go:510` and `accountletters.go:74`, the dobbyengine doc.go bullet, and `accountrename_test.go`. Covered, except the doc.go placement in finding 1.
4. `retiredMeaning` now gives `AccountKey` and `TaskAccountKey` "which keeps what it meant". The set is the test rows in `reinterpret_test.go` and `accountrename_test.go`, and the assertion in the integration test. Covered.
5. The carry's orch mail line, now ending "account fields included", and the skipped log line in `ensure`. No test or doc asserts the old wording; the grep found none. Covered.
6. The hub-wide step now writes `claude.yaml`, which `addRenamedAccountLetters` widens. The snapshot covers `claude.yaml` because `snapshotConfig` reads the whole config dir. The commit takes it through `reinterpreted`, and the hub-wide notice through `notices`. Covered.
7. Import allowlist in `seam_enforcement_test.go`, which gains `beamsetting` and `yamlengine`. No PATTERN entry names hubreconcile's import set (the grep of `pattern/` shows only cwd-resolution and config-layers). Covered as a repository rule. Whether the widening is a loosened check falls under the rubric's Loosened-checks bullet and belongs to the handler or the tests lens.
8. `PATTERN-config-layers` background, Config reinterpretation paragraph. It agrees with the Machine layer section ("No reconcile … reads, rewrites or removes the file") and with the per-task section's legacy-read bullet. The PATTERN.md one-line summary needs no change. The directive declares no PATTERN changes, so nothing was expected to land. The range's commits carry no `Pattern-Departure:` trailer, and none is needed. Covered.
9. hubreconcile `doc.go`'s Moved keys section and the `walkHub`/`reconcileHubWide`/`reconcileWorktree`/`carryMovedRunSettings` doc comments. They are consistent with each other.

**Findings:**

1. **LOW, consistency.** `internal/dobbyengine/doc.go:372-377`. The new account bullet is inserted above the line "Every path that checks the key takes the three alike and refuses any other value, naming them." That line belonged to the `LookupAutonomy` bullet, where "the three" are false, true and full. It now closes the account bullet, where "the three" has no referent and the claim is wrong: legacy account values are not refused. Evidence: `internal/dobbyengine/doc.go:367-377`. Fix: move the account bullet below that line so it ends the autonomy bullet again.
2. **MEDIUM, consistency.** `pattern/PATTERN-config-layers.md:202` and `internal/hubreconcile/doc.go:63-65`. Both say a rename waits while the *committed* list lacks its letter. `reconcileWorktree` (`walk.go:434`) and `carryMovedRunSettings` (`walk.go:492`) read the list from the board's working file through `hubAccountLetters`/`TopLevelValue`. When an uncommitted hand edit of the board's `claude.yaml` widens the list, the board is dirty, so the hub-wide pull is skipped (`bolt.go` `Pull`: "A dirty or diverged Bolt cannot be brought up to date"). The worktree rename then still runs against the uncommitted letter, so the docs claim an ordering the code does not hold. Evidence: `walk.go:434-439`, `accountletters.go:41`. Fix: put the code fix first; the correctness lens owns that. The doc follows whichever way it goes.

**Tool calls:**
- grep for callers, docs and assertions of `RenameWorktreeValues`, `RewriteRunSettings`, the old mail and log wording, and `account_letters` in `pattern/`. My context had definitions but no repo-wide search for stale references.
- sed of `internal/dobbyengine/doc.go:355-380` and `internal/hubreconcile/doc.go:38-66`. The diff hunks showed only three context lines, too few to judge where the new paragraphs were inserted.

No throwaway repositories were created.
