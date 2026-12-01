```yaml
lens: code-scope
outcome: reported
```

Lens: code-scope. I traced each change in the diff to the goal point or added entry that asks for it, and each decision to the changes that build it.

**Per change → decision**
- `hubgeom/tasksetting.go`: the board-link chain, `TaskSettingChainFromBoard`, `parentOfChain`, `worktreeAnchor`, and the loop and dangling-link handling → D2.
- `dobbyengine/tasksetting.go`: `TaskSettingPlace`, `AccountBeamAbsentError`, `lookupWithPlace`, `entryTaskSetting`, `fileTaskSetting`, and `LookupPlanAhead` losing `run_settings` → D2.
- `battencli/dobbyreads.go`: chain built from the board reading the tick holds → D2 (one board read per chain).
- `boardengine/task.go`: `checkProjectRunSettings` and the beam-project `run_settings` refusal → D2 (plain project `run_settings`).
- `boardengine/doc.go` and `boardcli/doc.go` text on project `run_settings` → forced by D2.
- `hubgeom/engineworktree.go`: the beam head override and the new `LookupAccount` signature → forced by D2.
- `hubgeom/doc.go` and `dobbyengine/doc.go` → forced by D2.
- `battencli/accountpick.go` `ResolveWorktreeAccount`, plus `wire.go` and `cli.go` (keep or fresh, refusal stops the create) → D5 creation side.
- `adoptcli` (`adopt.go`, `deps.go`, `foreground.go`): `ResolveAccount` with refusal, at both add sites → D5, and the added entry on takeover.
- `pairteardown/teardown.go` `dropAccountRow` → D5 (teardown drops the row).
- `shuttleengine.AccountKeeper.HeldAccount` and the `claudeengine` `HeldAccount`, plus its doc → forced by D11 (the `--text` row account).
- `hubgeom/beammodes.go` (Account read, `BoardSettingKeys`) and `boardengine/beammodes.go` (Account column) → D11 (root and beam values).
- `boardengine/render.go` (the `account:` run-field line and the facts-line account) → D11 (own values for task, note and plain project).
- `boardcli/accountlisting.go`, `text.go`, `cli.go` and `boardengine/listedaccount.go` → D11 `--text`.
- `docs/reference/claude-accounts.md` → D12.
- Glossary line → D12. The text matches the record's line exactly.
- `README.md` lines naming `account` → D12.
- The `PATTERN.md` entry → the declared PATTERN change of `PATTERN-config-layers`. It matches the declared text.
- The `pattern/PATTERN-config-layers.md` per-task section → D2's clause in D12. It drops "No board field carries a per-task beam setting".
- Tests in `dobbyengine`, `hubgeom`, `battencli`, `boardcli`, `boardengine` and `adoptcli` → forced by the changes above.
- Commit `1695f20dc`, which rewraps comments → forced by the traced changes; it is gate hygiene.
- No change traces to nothing.

**Per decision → changes**
- **D2:** built by the `tasksetting` changes in `hubgeom` and `dobbyengine`, `dobbyreads`, `boardengine` `checkProjectRunSettings`, `engineworktree` and the PATTERN changes.
- **D5 creation side:** built by `ResolveWorktreeAccount`, `wire.go`, `adoptcli` and `dropAccountRow`.
- **Added entry "resolved anew on takeover":** partly built. `adoptcli` resolves afresh only where adopt adds the pair (see finding 3).
- **D11:** built by `beammodes`, `render`, `accountlisting`, `listedaccount` and `text.go`. Tasks and notes show their own account as a line, not a column (see finding 1).
- **D12:** built by the docs, glossary, README and PATTERN changes. The docs still name pins (see finding 2).
- **Added entry "Accounts are registered per hub":** already in the tree at the review base. `checkAccountRegistered` is in `boardcli/runsettings.go:105,139-162` at `ae8ad966`, and `claudeengine` holds the registration-limited pick. The diff needs nothing for it.
- **Added entry "Every session shows the account line":** already in the tree at the base. `claudeengine/settings.go:264` has `statusLineCommand` on `default`, and `accountverbs_test.go:71` at `ae8ad966` asserts `default: [5h: 3%]`. Nothing needed.
- **Added entry "Old account keys read as absent with a warning":** already in the tree at the base. `claudeengine/accountconfig.go` handles `account_pins`. Nothing needed.

**Findings**

1. **MEDIUM, scope.** `internal/boardengine/render.go:982-995` (`runFieldLines`) and `:596-612` (`projectFacts`).
   - The goal's D11 point asks for "the README's account column with each task's, note's and plain project's own value". The record's D11 says the README "gains an `account` column holding each task's, note's and plain project's own value".
   - The diff adds a column only to the Settings table, for the root and the beams. A task's or note's own value renders as an `account: &lt;value&gt;` line inside its entry cell, and a plain project's value goes in its facts line.
   - No `Pattern-Departure:` trailer explains the different shape. The commit message `d3d7cb41` and `summary.md` describe it as a line, not a column.
   - Evidence: diff `006-internal-boardengine.diff` lines 226-263; `beammodes_test.go`'s `TaskOwnAccountLine` asserts `` `account: 2` ``.

2. **MEDIUM, scope.** `docs/reference/claude-accounts.md:39-41`.
   - The goal's D12 point asks for the doc rewritten "naming neither weights nor pins", and the acceptance criterion says it "mentions neither weights nor pins".
   - The rewritten doc keeps "The retired keys `claude.accounts` and `claude.account_pins` read as absent" and the example `--unset account_pins`. Those lines are context the diff left in place.
   - Evidence: grep of `docs/reference/claude-accounts.md`, lines 39 and 41.

3. **LOW, scope.** `internal/adoptcli/foreground.go:120-131` and `:328-336`.
   - The added entry "A worktree's account is machine-local and resolved anew on takeover" says the machine that takes a worktree over resolves the account afresh.
   - The diff resolves only where adopt adds the pair. When `deps.LocalPair(slug)` is true, as on a re-run after a refusal or with a pair already here, `TakeOver` runs and nothing is resolved.
   - The worktree then relies on its first launch. That fills only a worktree with no row: `rowAtLaunch` keeps and checks a usable task row (`claudeengine/accountrow.go:98-101`). So a row this machine still holds for the slug is kept, not resolved afresh.
   - `summary.md`'s "Design decisions" names only the case with no row.

Tool calls:
1. Grepped `docs/reference/claude-accounts.md` for weights and pins, and checked the review base for the retired-key handling and `checkAccountRegistered`. My context had only the doc's diff hunks, not its unchanged lines, and not the base state of the added entries.
2. `git grep` at the review base for the `default` status line. My context lacked the base state of the "Every session shows the account line" entry.

I created no throwaway repository.
