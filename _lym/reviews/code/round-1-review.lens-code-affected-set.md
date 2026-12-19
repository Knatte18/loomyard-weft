```yaml
lens: code-affected-set
outcome: reported
```

The code-affected-set lens left two members of the affected set wrong, both LOW. No other caller, reader, comment or test the diff affects is left wrong.

**Per change, the set found:**

- **`mergeUsage` drops a lacked window once its reset has passed** (`accountstore.go:121`):
  - Writers that reach it, all covered:
    - `writeUsage` from the self-reading at `selfreading.go:106`. It is called only when the parsed answer holds a window. A window the answer holds as null is dropped from the record only once its reset has passed.
    - `writeUsage` from the status line at `accountverbs.go:404`, fed by `parseStatusLine`. That parser drops out-of-range windows, and the same reset condition applies to them.
    - `takeHubReading` at `machineusage.go:68`. Its stored record has no windows, so nothing is dropped there.
  - Readers, all covered: they read the record as it stands.
    - `forecastAccount` sets `lacking` when a window is missing from a non-empty record (`forecast.go:225`).
    - `accountUsageOf` sets `Absent` (`accountadmit.go:111`).
    - `pickorder.go:72/77/108` and `accountreserve.go:148` use `lacking`.
    - `forecast.go:271/301/350` cover the fallback cap and the week.
    - `readingStale` (`selfreading.go:113`) reads the remaining windows' `ReadAt`.
    - `hasHeadroom` reads only `BlockedUntil`, which is kept.
  - Docs:
    - Covered: `doc.go:190-193`, the `forecast.go:144` and `:199` comments, and `beammodes.go:122` and `accountkeeper.go:288`, which are the `Absent` comments.
    - Covered: `battencli/overviewaccounts.go:29`, `claudecli/cli.go:252`, `beamcli/doc.go:309` and `docs/overview.md:624`. Their wording is still accurate.
    - **Not covered:** `docs/reference/claude-accounts.md:189` (finding 1).
  - Tests: `TestMergeUsage` rows are updated. The `writeUsage` calls in `accountverbs_test.go` start from empty records, so the drop does not affect them.
- **`writeExecutable` takes `syscall.ForkLock` and the python-row stub uses it** (`envfile_integration_test.go:28`, `hookcmd_integration_test.go:573`):
  - Callers covered: `envfile_integration_test.go:55-57` and `hookcmd_integration_test.go:573`.
  - The same pattern exists at `internal/testkit/lymbin/lymbin.go:296`.
  - No build tag separates the two files, so the shared helper compiles for both.
  - **Not covered:** the other stub writers in the same file that exec their stubs from parallel subtests (finding 2).
- **Commit messages and departures:** neither commit carries a `Pattern-Departure:` trailer, and none is needed. The directive declares no PATTERN changes.

**Findings:**

1. **LOW, consistency.** `docs/reference/claude-accounts.md:189` still states the old rule: "a window the account never reported never refuses".
   - The diff rewrote the matching sentence in `doc.go:190-193`, but this one was left as it was.
   - It now also misses that a window the account did report is dropped from the record once a later reading lacks it and its reset has passed. From then on it reads as absent and never refuses.
   - The user reference also never says that `lym claude account show` turns such a window from a stale figure into `absent`. Its line 340 describes the absent window only as part of the listing.
   - Evidence: `docs/reference/claude-accounts.md:189`, `:340`; `internal/shuttleengine/claudeengine/doc.go:190-193`.
2. **LOW, design.** The "text file busy" fix covers one stub writer, but sibling stub writers with the same exposure remain.
   - `hookcmd_integration_test.go:194` writes a `date` stub inside a `t.Parallel()` subtest and then execs it.
   - `newTurnHookFixture` writes the `turnhook` and `lym` stubs with plain `os.WriteFile` (`hookcmd_integration_test.go:265`, `:269`). It is called inside parallel subtests at `:334`, `:391` and `:441`, which then exec those stubs.
   - A child forked by another parallel test can hold any of these files open, as the commit describes. The writes at `:625` and `:693` run before `t.Parallel()` and are not exposed.
   - Evidence: `internal/shuttleengine/claudeengine/hookcmd_integration_test.go:184-194`, `:245-272`, `:332-334`, `:389-391`, `:439-441`.

I created no throwaway repositories.

**Tool calls:**
1. grep across the repository for the old absent-window wording: needed to find statements of the old rule outside the files the diff touches.
2. grep of `docs/reference/claude-accounts.md` and the account readers for absent and lacked windows: needed to find the user-facing docs and other readers.
3. sed of `claude-accounts.md:178-190, 336-345, 370-390` and `overviewaccounts.go:24-34`: needed to read the matching passages in full.
4. head of both integration test files, and a grep for doc-update rules: needed to check that the shared helper compiles for both files.
5. grep of `newTurnHookFixture` calls against `t.Parallel()` positions: needed to tell whether the sibling stub writers run in parallel subtests.
