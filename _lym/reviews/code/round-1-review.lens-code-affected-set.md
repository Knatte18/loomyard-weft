```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. For each change the diff makes, check what calls, reads or describes it, and report what the diff leaves wrong.

**Per change, the affected set and whether it is covered**

1. **`hubgeom.ListedAccounts` signature `(prime, slugs)`, and `ListedEntry` removed.**
   - Callers: `internal/boardcli/accountlisting.go:32` and `internal/hubgeom/beammodes.go:213`. Both are updated.
   - No reference to `ListedEntry` remains in any `.go` or `.md` file.
   - `TaskSettingChainFromBoard`, `LookupWithSource` and `IsAccountBeamAbsent` keep their other callers in `beamcli`, `battencli`, `hubgeom/autonomy.go`, `hubgeom/tasksetting.go` and `hubgeom/beammodes.go:227`. Covered.
   - Rule documents: `pattern/PATTERN-config-layers.md:187-188` still says `ListedAccounts` reads "the account each entry uses … through the same lookup and the pin of the task's worktree row". The diff leaves this stale. **Not covered: finding 1.**
2. **`listedAccountCells(location, listed)` lost its `boardDir` parameter.** The one caller, `internal/boardcli/cli.go:158`, is updated, and so is the test. Covered.
3. **`boardengine.ListedAccount` fields (Number, Letter, Unread), `Cell`/`Text` output, and `accountArrow` and `resolved` removed.**
   - No leftover reference to `RowLetter`, `UnresolvedBeam`, `.resolved()` or `accountArrow`.
   - `render.go`'s `accountCell` and `accountText` and `view.go`'s Account field are updated.
   - `internal/boardcli/text.go` (`RenderCompact`) only pads whatever cell it is given, so it needs no change.
   - The `hubgeom` integration tests (`beammodes_integration_test.go:146`, `:273`) expect an empty map, which still holds. Covered.
4. **Old cell wording (`auto → B`, `(inherited)`, `not on this machine)`, "latest session took").** A search over `.go`, `.md`, `.js`, `.html` and `.tmpl` files finds none left. Covered.
5. **Account column behaviour in the README, `board.html` and `--text`.**
   - The package docs of `boardengine`, `boardcli` and `hubgeom` are updated, and so is `docs/reference/claude-accounts.md`.
   - The doc's claim that `lym claude account show` prints both the setting and the recorded letter holds: `ShowAccounts` (`internal/shuttleengine/claudeengine/accountverbs.go`) prints "row %s, running on account %s" and "%s %s, set in %s". Covered.
6. **`shuttleengine.HeldAccount.Letters` added, and `Claude.HeldAccount` now reads `claude.yaml` and the registry.**
   - The one non-test caller is `internal/hubgeom/listedaccount.go:58`. Only Claude implements `HeldAccount`.
   - The interface doc at `internal/shuttleengine/accountkeeper.go:16` was reworded from "without writing" to "without writing it". **Not fully covered: finding 2.**
7. **Declared PATTERN changes.** The directive declares none, and the diff touches no file under `PATTERN.md` or `pattern/`. Nothing to land.
8. **Commit messages.** There are no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers, and none is needed: the change is a feature with no bug fix. The old test rows that were dropped pin behaviour the entry removes. Covered.

**Findings**

1. **MEDIUM, consistency.** `pattern/PATTERN-config-layers.md:187-188` still describes `hubgeom.ListedAccounts` as reading "the account each entry uses … through the same lookup and the pin of the task's worktree row".
   - After the diff, `ListedAccounts` reads only each running task's worktree row and the hub letters that map to its number now, with no lookup and no pin (evidence: the `004-internal-hubgeom.diff` hunk in `internal/hubgeom/listedaccount.go`).
   - This repository rule document is left stale. The fix is to reword the bullet to: the account a running task runs on, read only by `hubgeom.ListedAccounts` from its worktree row and the hub's current letters.
2. **LOW, consistency.** The `HeldAccount` interface doc at `internal/shuttleengine/accountkeeper.go:16` says it reads "without writing it".
   - Through `lettersNow` → `registeredAccounts` → `registeredNumbers` (`internal/shuttleengine/claudeengine/accountregistry.go:84-89`), Claude's `HeldAccount` now seeds and writes the machine registry when the hub sets no letter list and no registry exists yet.
   - Its board-render caller, `internal/hubgeom/listedaccount.go:58` via `readEntryAccounts`, can therefore write machine state.
   - The interface contract should say so, the way `ShowAccounts`' doc does ("It writes only the registry's one-time seed").

**Tool calls**

1. Searched the repository for leftover old cell wording and `ListedEntry`/`RowLetter`, because the context only showed the diff's own files.
2. Listed the files that name the account column, cell, `ListedAccount` or `HeldAccount`, and read `ShowAccounts`, to find readers outside the diff and to verify the doc's `account show` claim.
3. Grepped the account lines of `beammodes_integration_test.go`, `boardcli/text.go`, `PATTERN-config-layers.md` and `hubgeom/doc.go`, to check the readers the previous call found.
4. Read `pattern/PATTERN-config-layers.md` lines 180-195 and the diff stat for `pattern`/`PATTERN.md`, to read the stale rule in context and confirm the diff did not touch it.

I created no throwaway repositories.
