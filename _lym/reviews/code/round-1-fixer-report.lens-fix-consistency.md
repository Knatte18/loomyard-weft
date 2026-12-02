```yaml
lens: fix-consistency
outcome: reported
```

Task: check the fix change set (fix-consistency lens) for stale siblings and twins.

**Findings**

1. **MEDIUM** — `docs/reference/claude-accounts.md:80-81` (the pick section).
   - The F4 cap makes this text false: "A window's headroom is its threshold, or 100 without one, less its used percentage, and its pace is that headroom over the hours left to its reset."
   - The same page describes the pace as a per-window rule, with no cap by a longer window.
   - Under the new rule a five-hour window's headroom is also capped by a seven-day window that has a reading ahead of now.
   - The doc is the operator-facing statement of the rule this fix changed, and it was not updated.

2. **LOW** — `accountpick.go`, the `quotaExpiry.headroom` field comment ("its threshold, or 100 without one, less its use").
   - The field now holds the capped value, and `text()` prints it. The comment is stale.

3. **LOW** — `doc.go:53` and `claude-accounts.md:95`.
   - Both say "both retired keys are removed" or "Both retired keys are then removed."
   - F10 made the migration remove `claude.account_pins` only when the file held it. The twins were left unchanged. `doc.go:53` also still says only "both retired keys are removed", with no mention of pins being conditional.

4. **LOW** — `cli.go` `accountShowCmd` Long and `claude-accounts.md:119-120`.
   - Both describe the per-account fact as "fastest-expiring window".
   - F11 made `ShowAccounts` print `passed over` in that place for an account without headroom. Neither the help nor the doc says so.

5. **LOW** — the doc comment of `TestClaude_MigratesTheRetiredAccounts` in `accountmigrate_test.go`.
   - It lists the cases where the file "stays as it is" as "a file that registers an account, or a list naming no numbered directory".
   - The new `AnEngineToldNoAccountDirectoryLeavesTheFileAsItIs` row is not named there.
   - The same comment's "the list registers each numbered directory ... with its windows" no longer says the first of two entries naming one number wins, or that out-of-range thresholds are dropped (F15).

**Tool calls**
1. `sed` of `claude-accounts.md` lines 70-88, plus a grep for "discard" in docs and `doc.go`. My context held only the grep around "retired" for that file, so it lacked the pick section and whether other docs describe the pace rule.

No throwaway repositories were created.
