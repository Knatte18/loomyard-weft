---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    location: internal/shedadapters/bouncer.go#operatorSettles
    origin: lens:code-correctness
    summary: "The hard-cap operator-alone Reason, notice and brief name only the accept-held override or an unread beam.yaml as the fix, though HardCapOperatorAlone is also true when the level itself did not read."
    fix: "In `operatorSettles` (internal/shedadapters/bouncer.go, package shedadapters) and the `none while the settlement table's accept-held cell` line of `decideVerbs` (internal/shedadapters/bouncerdecision.go), also name the unread `beam.autonomy` value as a cause and its fix, as `unreadLevelFix` in internal/loomcli/circling.go words it: fix the beam.autonomy value the lym log names. The Bouncer has no way to tell the three causes apart from `HardCapOperatorAlone() bool`, so either name all three causes in the one sentence, or have the hook return the cause text. Add the unread-level wording to the existing TestBouncer_HardCapAwaitsOperator row that builds the hook as true. Unverified: whether the hook's `bool` can carry a cause without widening BouncerConfig, since the Bouncer only reads the bool."
  - id: F2
    severity: MEDIUM
    class: decision
    location: internal/configreg/configreg.go#CheckResult
    origin: handler
    summary: "D8 says the config check refuses an override outside its row's allowed verdicts, but the diff runs the check only on a write: a hand-edited file passes `CheckLoad` and every other check until a later write."
    fix: "Two choices for the run's parent. Accept the gap: the plan's Shared Decisions state the check runs on writes alone so a hand edit never stops a load, and the lookup reads a refused cell as unset with a warning; leave the code as it is. Or build what is missing: run `dobbyengine.CheckAutonomyCells` also from a read-only check path of the beam module (the one `lym config` runs over a module's stack without writing, and the hub reconcile's report), without making `LoadConfig` fail. Unverified: I did not find a read-only `lym config` check verb in internal/configcli, so the second choice needs one named first."
  - id: F3
    severity: LOW
    class: decision
    location: internal/hubgeom/tasksetting.go:101
    origin: lens:code-correctness
    summary: "For a slug the board lacks, `parentOfChain` marks the head place `Entry`, so `LookupAutonomyCells` skips it and a beam read under its own name without a board entry never reads its own beam.yaml, though its parents' files are read."
    fix: "Two choices. Accept the gap: a beam is a board project entry in the normal flow, and the board path (`TaskSettingChainFromBoard`) already reads a beam's file. Or build what is missing: have `parentOfChain` mark a head whose worktree is a beam in a way `LookupAutonomyCells` can tell from a task head, then add a row to TestLookupAutonomyCells or hubgeom's TestAutonomy for a beam read under its own name with no board entry. Unverified: how a head's kind can be read from the worktree alone, since the board is the source of `Kind` and `Beam`."
  - id: F4
    severity: LOW
    class: consistency
    location: internal/stopclass/cells.go:735
    origin: lens:code-correctness
    summary: "While a place is unread, `Decide` ignores overrides and answers the narrowest verdict, but `ResolveCells` checks the override case first, so an override equal to that verdict shows `set in <source>` instead of the unread place."
    fix: "In `ResolveCells` (internal/stopclass/cells.go, package stopclass) put the unread case before the override case: when `len(reading.Unread) > 0` and the cell is overridable, never set `Source`, and set `UnreadPlace` to `reading.Unread[0].Place` when the verdict differs from the shipped one. Add one row to the existing resolved-cells assertions in TestDecide_ActionRows's table or the beamcli JSON test whose unread place and override give the same verdict."
  - id: F5
    severity: LOW
    class: design
    location: internal/boardengine/autonomypage.go:34
    origin: lens:code-correctness
    summary: "When the root's level did not read, the reading holds no overrides and no unread place, so AUTONOMY.md renders the shipped table and says nothing about the failed read."
    fix: "In `renderAutonomyPage` (internal/boardengine/autonomypage.go, package boardengine) add a line before the table when `!modes.RootCells.Read`, saying the root's level did not read and that the table below is the shipped one, with the way forward `lym beam autonomy` prints. `BeamModes.RootCells` is a `stopclass.Reading`, so `Read` is visible there."
  - id: F6
    severity: LOW
    class: consistency
    location: pattern/PATTERN-autonomy-table.md:21
    origin: lens:code-affected-set
    summary: "The background still says an unread level answers the row's unread column, and two comments repeat it, but each row's unread field is now a verdict."
    fix: "Change `the row's unread column` to `the row's unread verdict` in pattern/PATTERN-autonomy-table.md line 21, in the comment above `deliversBatchedAt` in internal/dobbyengine/reportflush.go (line 69) and in the comment above `tidyRemovesNotes` in internal/dobbyengine/tidy.go (line 334)."
  - id: F7
    severity: LOW
    class: consistency
    location: internal/slackcli/doc.go:22
    origin: lens:code-affected-set
    summary: "The package doc still says the relay bounds the orch's own creel posts to the SLACK program, but this diff removed the relay's refusal."
    fix: "Delete the clause `the relay, not the hook, bounds the orch's own creel posts to <shortname>:SLACK` from the sentence at internal/slackcli/doc.go line 22, and keep `The pane shows every reply` only if it still adds something."
---

### [MEDIUM] Hard-cap operator-alone text misses the unread-level cause

**Location:** internal/shedadapters/bouncer.go#operatorSettles
**Issue:** `HardCapOperatorAlone` asks `accept-held` and is true for every `held` answer, an unread level included, since the row's unread verdict is `held` (D9). The text that tells the operator what to do names only the `accept-held` override or a beam.yaml that does not read. A level that did not read is a third cause, and the old text named it. The operator is pointed at the wrong fix there. `circling.go` already words all three causes.

### [MEDIUM] Override check runs on writes alone, not as a config check

**Location:** internal/configreg/configreg.go#CheckResult
**Issue:** D8 says `lym config beam --set` refuses an override outside the row's allowed verdicts, and so does the config check on a file holding one. The diff wires `CheckResult` into `setChecked` and `writeHubWide` only, and `CheckLoad` passes over the key. The plan's Shared Decisions state this on purpose. The acceptance criterion for `internal/configcli` names the config check, and the one test row the diff adds covers a write over a file holding a refused value. The choice is the run's parent's.

### [LOW] A beam without a board entry never reads its own overrides

**Location:** internal/hubgeom/tasksetting.go:101
**Issue:** In `parentOfChain` the head place is `Entry: head`, and `LookupAutonomyCells` skips every `Entry` place, so a beam worktree read under its own name when the board has no entry for the slug skips its own beam.yaml. The board path reads a beam's file. Tests cover the board path only.

### [LOW] ResolveCells can label a narrowed cell as overridden

**Location:** internal/stopclass/cells.go:735
**Issue:** `Decide` answers the narrowest verdict while a place is unread, whatever the override. `ResolveCells` tests the override case first, and its test `resolved.Verdict == override.Verdict` passes when the override happens to equal the narrowest verdict, so the display names the override's source for a verdict the unread place decided.

### [LOW] AUTONOMY.md is silent when the root's level did not read

**Location:** internal/boardengine/autonomypage.go:34
**Issue:** `hubgeom.BeamModes` takes the root's reading from `AutonomyWithRefusal`, which holds no override and no unread place when the level did not read. `ResolveCells` then renders the shipped cells, and the page does not say the level failed to read.

### [LOW] "unread column" wording is stale

**Location:** pattern/PATTERN-autonomy-table.md:21
**Issue:** The diff turned each row's unread field into a verdict and reworded the other texts, but this background line and the comments in `reportflush.go` and `tidy.go` keep `unread column`.

### [LOW] slackcli package doc names a relay bound that no longer exists

**Location:** internal/slackcli/doc.go:22
**Issue:** The sentence says the relay, not the hook, bounds the orch's own creel posts to the SLACK program. The diff removed `orchPostRefused`, so nothing bounds them.

## Rejected

- code-scope finding 1 (`RowReports` and `RowEnforcement` in `export_test.go`): a test-only helper in a `_test.go` file is what PATTERN-test-only-code allows, and the lens itself found no defect.
- code-scope finding 2 (the D3 clause that a report line reaches Slack only inside a reply rests on prose alone): the added entry that drops the relay's refusal settles it, and the lens judged it covered by that entry.
