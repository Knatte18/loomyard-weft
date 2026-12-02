---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-config-layers.md:187
    summary: The config-layers background still says hubgeom.ListedAccounts reads the account each entry uses through the per-task lookup and the row's pin, which the diff removed.
    fix: "In pattern/PATTERN-config-layers.md, replace the bullet at lines 187-188 (\"The account each entry uses, which the board files and `lym board list --text` show, is read only by `hubgeom.ListedAccounts`, through the same lookup and the pin of the task's worktree row.\") with: \"The account a running task runs on, which the board files and `lym board list --text` show, is read only by `hubgeom.ListedAccounts`, from the task's worktree row on the rendering machine and the hub letters that map to its account number now; no setting lookup is involved.\" Keep the semantic line breaks under 120 characters."
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/shuttleengine/accountkeeper.go:16
    summary: HeldAccount is documented as a read without writing, but Claude's HeldAccount now seeds the machine's account registry when the hub sets no letter list and no registry exists, so every board render and list --text can write it.
    fix: "In internal/shuttleengine/accountkeeper.go, reword the HeldAccount interface comment to say it writes no row and may write only the engine's one-time machine-local seed of state it reads, such as an account registry. In internal/shuttleengine/claudeengine/accountkeeper.go's HeldAccount doc, replace \"While the hub sets no list of letters it reads the machine's registry, which a machine with none has seeded.\" with \"While the hub sets no list of letters it reads the machine's registry, seeding it on a machine that holds none.\" Doc change only; the code stays."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-tests
    location: internal/boardcli/accountlisting_integration_test.go#TestListedAccountCells
    summary: The tier-1 listing test carries the unlettered corner row, which tier-0 tests already pin.
    fix: "In TestListedAccountCells, drop the \"unlettered\" worktree from the AddPairWith slug list, its row from the accounts file, its BriefTask from listed and its want entry, and drop the doc line \"A number no hub letter maps to shows alone.\" The case stays pinned by NoHubLetterMapsToTheNumber in TestClaude_HeldAccount_NamesTheHubLettersOfItsNumberNow and NoHubLetterShowsTheNumberAlone in TestListedAccount_Text. Keep the remapped row, which pins the end-to-end composition. Unverified: that the remaining rows still fail when the listing's letter lookup is broken; the remapped row should, since it expects B where the row recorded C."
---

The diff makes the change the board entry asks for.
Every view, the README's Account column, `board.html` and `list --text`, now shows a running task's worktree-row number with the hub letter that maps to it now, as `A [1]` or `[1]`.
No view shows `runs on`, `(inherited)`, `auto → B` or an entry's own account field any longer.
`lym claude account show` already prints the setting and the recorded letter (`internal/shuttleengine/claudeengine/accountverbs.go:170-195`).
No callers of the removed `ListedEntry`, `RowLetter`, `UnresolvedBeam`, `accountArrow` or `resolved` remain.
The letter lookup handles several letters by taking the first alphabetical one, the same letter an `auto` pick records, handles none by showing the number alone, and handles a remap by reading the hub list and machine map at render time.

### [MEDIUM] The config-layers background describes the old account lookup

**Location:** pattern/PATTERN-config-layers.md:187
**Issue:** The bullet says `hubgeom.ListedAccounts` reads "the account each entry uses … through the same lookup and the pin of the task's worktree row".
After the diff it reads only each running task's row and the hub's current letters (`internal/hubgeom/listedaccount.go`, diff piece 004), so the repository's rule document now misdescribes the code.

### [LOW] HeldAccount's no-write contract is no longer exact

**Location:** internal/shuttleengine/accountkeeper.go:16
**Issue:** `lettersNow` calls `registeredAccounts` while the hub sets no list, and `registeredNumbers` seeds the registry through `updateRegistry` when none exists (`internal/shuttleengine/claudeengine/accountregistry.go:84-89`).
The interface comment was reworded only to "without writing it", and the Claude doc's "which a machine with none has seeded" reads as if the seed happened elsewhere.
The write is locked and idempotent, so only the documentation is wrong.

### [LOW] The integration test repeats a tier-0 corner

**Location:** internal/boardcli/accountlisting_integration_test.go#TestListedAccountCells
**Issue:** The `unlettered` row (`account [9]`) repeats cases the cheap tests `TestClaude_HeldAccount_NamesTheHubLettersOfItsNumberNow` and `TestListedAccount_Text` already hold.
An expensive test should drive the broad flow, and this corner never broke before.

## Rejected

- A failed letter lookup, from a `claude.yaml` or registry that does not read, makes the whole cell `not read` instead of `[n]` (lens:code-correctness). Not a defect: `[n]` would claim that no hub letter maps to the number, which is false. `not read` is the honest cell, and a broken config is visible this way.
- The `remapped` row of `TestListedAccountCells` duplicates the tier-0 remap row (lens:code-tests). It is the one row that pins the whole listing composition, from the hub's list through the engine to the cell, so it is kept.
- `list --text` reads the account of a done task while `readEntryAccounts` skips done tasks (noted by lens:code-scope). A done task's worktree goes at teardown, so the case needs a leftover worktree row. I did not establish that this can happen, so I am not raising it.
- The README's Settings table and an open plain project's facts line still show account settings. Those are a place's configuration, not a running task's cell. The entry's "nothing else" and "the setting ... stay out" cover each running task's account.
