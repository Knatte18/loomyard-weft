```yaml
lens: code-scope
outcome: reported
```

Task: trace the diff's changes to the goal points of the board entry under `## Goal`, from the code-scope lens.

**No scope findings.** Every change traces to a goal point or is forced by one, and every goal point has a change that builds it.

**Decisions.** The record has no `## Decisions` headings and no `Added after Discussion` entries, so the decisions are the goal points of the entry's `## Idea`:

- **G1:** every board view (the README, board.html and `--text`) shows, for every running task, always, the account its sessions run on, and nothing else.
- **G2:** that account is the worktree row's number with the hub letter that maps to it now, as `account A [1]`, or `account [1]` when no letter maps.
- **G3:** the setting and the letter recorded at launch stay out of the board views, and `lym claude account show` in the worktree shows them.

**Per change:**

| # | Change | Traces to |
|---|---|---|
| C1 | `shuttleengine.HeldAccount.Letters`, `Claude.lettersNow`, and `HeldAccount()` filling `Letters` (`internal/shuttleengine/accountkeeper.go`, `claudeengine/accountletters.go`, `claudeengine/accountkeeper.go`) | G2 |
| C2 | `boardengine.ListedAccount` reshaped to Number, Letter and Unread; `Cell` renders `A [1]` or `[1]`; `Inherited`, `UnresolvedBeam`, `RowLetter`, the arrow and `(inherited)` removed (`internal/boardengine/listedaccount.go`) | G2, G3 |
| C3 | `hubgeom.ListedAccounts` reads only the worktree row and the first current letter, with no project-chain lookup; `ListedEntry` removed; `readEntryAccounts` covers open tasks only (`internal/hubgeom/listedaccount.go`, `beammodes.go`) | G1, G2, G3 |
| C4 | `render.go` `accountCell` and `accountText` no longer fall back to the entry's own `account` field (`internal/boardengine/render.go`) | G3 and G1's "nothing else" |
| C5 | The `list --text` account cells cover tasks only and no longer read the board (`internal/boardcli/accountlisting.go`, `cli.go`) | G1 |
| C6 | Docs: `docs/reference/claude-accounts.md`, the `doc.go` files of boardcli, boardengine, hubgeom and claudeengine, and the `view.go` and `beammodes.go` field comments | Forced by C1–C5 |
| C7 | Tests: `TestListedAccountCells`, `TestRenderToDisk_ShowsTheAccounts`, `TestListedAccount_Text`, and the new `TestClaude_HeldAccount_NamesTheHubLettersOfItsNumberNow` | Forced by C1–C5 |
| C8 | The `AccountKeeper.HeldAccount` interface comment changes "without writing" to "without writing it" (`internal/shuttleengine/accountkeeper.go:16`) | Forced by C1, since the new letters read can reach the registry |
| C9 | Commit 8026fce34 re-breaks the comment lines | Forced by C6 and C7 |

**Per decision:**

- **G1:** built by C3, C4 and C5.
- **G2:** built by C1, C2 and C3.
- **G3:** built by C2, C3 and C4. The `account show` half needs no change: `ShowAccounts` already prints the row's value and recorded letter, and the setting with the place that set it (`internal/shuttleengine/claudeengine/accountverbs.go:170-195`).

**Checked and not raised:**

- The README Settings table still shows the root's and each beam's `beam.account` and `beam.task_account`, and an open plain project's facts line still shows its own `account`. Neither is a running task's cell; the entry's "nothing else" and "setting stays out" are about each running task, so these are outside the entry.
- One thing outside my lens, for the correctness or tests lens: the `--text` listing (`internal/boardcli/accountlisting.go`) keeps every task whatever its status, while `readEntryAccounts` (`internal/hubgeom/beammodes.go`) skips done tasks. A done task whose worktree row is still present would then show an account in `--text` but not in the README.

Tool calls:
1. Read `internal/shuttleengine/claudeengine/accountverbs.go:140-200` to confirm that `lym claude account show` already prints the setting and the recorded letter (G3). Only the line numbers from the earlier grep were in context, not the body.

Throwaway repositories created: none.
