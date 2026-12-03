---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/hubreconcile/walk.go:434
    summary: reconcileWorktree reads the letter list from the board's working file, so with the hub-wide step skipped on a dirty board it renames a worktree's beam.yaml to a letter only an uncommitted edit lists
    fix: "Hold every legacy-number rename in a worktree's beam.yaml unless this walk's hub-wide step ran, so a rename never relies on the working file. (1) Give reconcileWorktree a parameter, such as listCommitted bool. walkHub passes !hubWideSkipped for the prime and for every pair. reconcilePair passes false, since a pair call runs no hub-wide step. (2) While it is false, hand RenameWorktreeValues a letter list that holds no letter. Today an empty AccountLetterList holds every letter (internal/dobbyengine/accountrename.go:27), so add a way to express the hold, such as a holdNumbers bool parameter on RenameWorktreeValues that makes every legacy number report held. The default-to-auto rename still proceeds. (3) Keep the doc comments of reconcileWorktree (walk.go:371-372) and internal/hubreconcile/doc.go:63-65 true to the new rule: a worktree's number rename also waits while the hub-wide step is skipped, and on a pair call. (4) Add to TestEnsure_RenamesLegacyAccountValuesToListedLetters, or as a row beside it, a walk with an uncommitted board claude.yaml listing [A, C]. Assert that the prime's beam.yaml keeps account: 3. Unverified: that the board's dirty skip comes before the worktree reconciles in that fixture; it does in the code read (bolt.go runPull, BoltSkipDirty)."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/hubreconcile/accountletters_integration_test.go:222
    summary: no test catches the entry carry dropping or altering an entry's run_settings when only its account field is renamed, a break that loses board data
    fix: "In TestEnsure_RenamesLegacyAccountValuesToListedLetters, after the second walk, decode board.json's with-settings entry's run_settings. For example, extend boardAccounts' decoded struct with a RunSettings map[string]any field tagged json:\"run_settings\", or add a sibling helper. Assert with reflect.DeepEqual that it equals map[string]any{\"drift\": map[string]any{\"scope\": \"full\"}}. Unverified: that the assertion fails once RewriteEntrySettings (internal/boardengine/runsettings.go:69) stops writing back the rewritten run_settings."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/dobbyengine/doc.go:372
    summary: the new account bullet splits the LookupAutonomy bullet from its closing line, so the line about the three values now closes the account bullet and wrongly says every other account value is refused
    fix: "Move the five lines of the account bullet (from \"- RenameWorktreeValues and RenameEntryAccount rename an older build's account value,\" through \"RenamedAccountLetters lists the letters those renames write, so the hub's list can take them first.\") below the line \"Every path that checks the key takes the three alike and refuses any other value, naming them.\". That line then ends the LookupAutonomy bullet again, and the account bullet follows it."
  - id: F4
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:62
    summary: "the Blast radius names reconcile, but a wrong rename breaks the account every launch resolves: board entries' account fields, every worktree's beam.yaml and the hub's letter list"
    fix: "Change the line to **Blast radius:** accounts. The line stays one word."
---

### [MEDIUM] The worktree rename trusts the board's working list, not the committed one

**Location:** `internal/hubreconcile/walk.go:434`

**Issue:** The record says a rename whose letter the committed list lacks waits for a later walk.
`reconcileWorktree` reads the list through `hubAccountLetters`, which reads `configengine.TopLevelValue(Dirs{Board})`, the board's working file.
That holds when the hub-wide step committed this walk, because the step only writes to a clean board.
A board that is dirty skips the hub-wide step (`fabricengine` `runPull`, `BoltSkipDirty`), but the prime and every pair are still reconciled.
Take an operator's uncommitted edit of `claude.yaml` that lists `C`.
The walk then commits `account: C` into the prime's tracked `beam.yaml` while the committed list lacks `C`.
Another machine reads the committed list and refuses the letter (`claudeengine` `readChoice`), though the legacy `3` would have loaded.
`reconcilePair` has the same gap, since it runs no hub-wide step.
The doc claims in `pattern/PATTERN-config-layers.md` and `internal/hubreconcile/doc.go` that a rename waits on the committed list become true once the code holds the rename.

### [MEDIUM] No assertion that the entry carry keeps run_settings beside an account rename

**Location:** `internal/hubreconcile/accountletters_integration_test.go:222`

**Issue:** `RewriteEntrySettings` now writes back both `RunSettings` and `Account` for every entry with a change line.
The integration test's `with-settings` entry is exactly the account-only change on an entry with `run_settings`.
But `boardAccounts` decodes only `slug` and `account`, so a carry that dropped `drift.scope` would pass every test.

### [LOW] Account bullet in the dobbyengine package doc splits the LookupAutonomy bullet

**Location:** `internal/dobbyengine/doc.go:372`

**Issue:** The line "Every path that checks the key takes the three alike and refuses any other value, naming them." belonged to the `LookupAutonomy` bullet.
It now ends the account bullet, where "the three" has no referent and the refusal claim contradicts the legacy reading.

### [LOW] Blast radius names less than the change can break

**Location:** `_lym/landing/summary.md:62`

**Issue:** The change rewrites board entries' `account` fields, tracked `beam.yaml` in every worktree and the hub's `claude.account_letters`.
A wrong rename sends launches across the hub to the wrong account, or gets them refused, which is wider than the reconcile walk.
The `one-way` door is right: the change rewrites a board record and tracked config that a revert does not undo.

## Rejected

- code-correctness LOW 2 (the board push lags the worktree rename): the record asks that the list be committed before the rename, which the walk meets, and the lens itself finds no violation.
- code-correctness LOW 3 (a malformed `claude.account_letters` fails the walk): every `claude` load already refuses that file, and the walk's refusal names the file and the way forward, as the walk does for any other invalid config file it reads.
- code-tests LOW F2 (the import allowlist widened without a `Loosened-Check:` trailer): the allowlist is no tolerance or assertion limit with a measurable cause. The two entries are direct dependencies of the new `configengine.Set` call and of the `beamsetting` constants, and the seam test still refuses every other import.
- code-affected-set MEDIUM 2 (the docs claim a committed-list ordering the code does not hold): this is the same defect as F1, and F1's fix makes the docs true.
