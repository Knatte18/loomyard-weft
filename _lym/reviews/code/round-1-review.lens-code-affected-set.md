```yaml
lens: code-affected-set
outcome: reported
```

Task: review the change's affected set, meaning what its edits force outside the lines they touch.

**Affected-set list**

| Change | Set found | Covered? |
|---|---|---|
| `pairRemover` removed; `removeThrough` takes `*fabricengine.Topology` | One production caller, `New` (`teardown.go:283`), already passes a `*Topology`. The interface's fake-driven test went with it. The chokepoint guard exempts `internal/pairteardown/`. | Yes |
| `export_test.go` and `ClosePairPullRequestForTest` deleted | No users left. The four remaining `…ForTest` seams in `export_integration_test.go` each have a user in another test file. | Yes |
| Tests and fakes deleted | No `PATTERN` file, `cmd/lym` list or code comment names a deleted test; my own search covered the main names, the earlier stale-name search the rest. `docs/benchmarks/test-redundancy.md:1845` names `TestTeardown_CallSequence`, which still exists. Hits in research data are history. | Yes |
| `TestReadRun` cut to 13 rows | `PATTERN-run-fsm.md:21` names it as holder. The rows for the park mark and for both parent reads remain. The comment at `followup.go:21` is unchanged, and `TestReadRun_RowNamesMatchTheBattenRecipe` still backs it. | Yes |
| `TestPushRun_HandsOverOnATakeover` kept | `PATTERN-run-fsm.md:70` | Yes |
| `WriteHold` uses reduced | Allowlist entry `cmd/lym/testonlycode_linux_test.go:69` names pairteardown's tests. `runread_integration_test.go:41` still calls it. | Yes |
| Package fakes changed | `no-fake-other-modules.md`, its `loom-landing.md` rows and the `README.md` outcome were updated and agree with each other. | Yes |
| Tests of production helpers deleted (`TestLogArchive`, `TestCloseOpenPullRequest`, `TestDropPairRunMail_InstalledDropper`) | Every function keeps a production caller, so the test-only-code guard is not hit. Some injection points inside them lost their only user. | **No, see finding 1** |
| Ledger entry in the removal flow without `HeldRecords` (`7251e5dc3`) | Only that step reads the entry. | Yes |

No stencil wording is affected. No `PATTERN` change is declared, and I found none needed.

**Findings**

1. **LOW, `consistency`, `internal/pairteardown/archive.go:195`**
   - **Summary:** The deleted tests leave test-only injection points in production code that nothing varies any more.
   - **`logArchive.removeAll` and `logArchive.now`:** the one construction left passes `os.RemoveAll` and `time.Now`. Only the deleted `archive_test.go` passed anything else (base lines 117–186, a failing `removeAll` at 186).
   - **`closeOpenPullRequest`'s `api` parameter:** both calls, `pullrequest.go:50` and `:77`, pass the same `openClient`. Only the deleted test passed another (base `teardown_test.go:1714`).
   - **The `restore` result of `InstallRunMailDropper` (`runmail.go:20`):** its one caller, `internal/orchcli/runmail.go:19`, discards it. Only the deleted `runmail_test.go:27` and `:52` used it.
   - **Rule:** the change removed `pairRemover` for this same reason. The loaded `testing` skill says to "delete code that only the tests used".
   - **Fix:** call `os.RemoveAll`, `time.Now` and `pullrequest.Open` directly, and drop the `restore` result. If the decision record's limits on production edits exclude this, name the leftovers in the change description.

**Tool calls**
1. Stale-name search, export seams, `PATTERN-run-fsm` holders and the redundancy doc: the context had the holders' line numbers but not their text. The first `git grep` in it failed on a bad pathspec.
2. Use counts for the export seams and package functions: the context had no caller counts. Its last search failed the same way.
3. Diff of `removal.go`, the docs and `runread_integration_test.go`, plus the remaining `TestReadRun` rows: the summary had dropped the exact hunks.
4. Repeat of the failed name search, `WriteHold` users, kit helpers without users, and the full commit message: none were verified in context.
5. Base-against-head users of the injection points and row-name pins, plus `PATTERN-test-only-code`: the context lacked the base-side callers.

I created no throwaway repository.
