---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: contracts/specs/raddle-proposal-spec.md:163
    summary: The spec's worked example rests a discussed tapestry part's cost on the cell tapestry/standard/stored_record true, which the cost report now always leaves empty.
    fix: "In contracts/specs/raddle-proposal-spec.md, change the example's `cells` entry at line 163 to `{\"recipe\": \"jacquard\", \"profile\": \"standard\", \"stored_record\": true}`, and change `cost_line` at line 156 from \"the tapestry cell reads too few runs\" to \"the jacquard cell reads too few runs\". After the `cells` bullet at line 62, add one line saying that a part filed as a discussed tapestry part is costed from the jacquard cell with `stored_record` true, since `lym report cost` counts such runs there. Lines 161 and 162 name the part's recipe, not the cell, and stay."
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: tools/tokencount/tokencount.sh:13
    summary: The tokencount wrapper scripts still say the default selection counts tapestry and darn runs, though countedRecipes now holds jacquard too.
    fix: "In tools/tokencount/tokencount.sh line 13 and tools/tokencount/tokencount.cmd line 12, change \"the most recently active tapestry and darn runs that\" to \"the most recently active tapestry, jacquard and darn runs that\". Keep each file's comment prefix (`#` and `REM`)."
  - id: F3
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:53
    summary: "The change description's Merge danger blast radius names only the report, but the diff also changes batten's child-recipe admission, the loom arbiter's run description and tokencount's default selection."
    fix: "In _lym/landing/summary.md under `## Merge danger`, replace `**Blast radius:** report` with a blast radius naming batten (a task worktree's bootstrap verb now starts a jacquard child), the loom arbiter's recipe description (a jacquard run reads as driven from its stored decision record), `lym report` (run selection, phase tables and cost cells) and tools/tokencount (default selection, header and error text). Keep the door two-way."
---

### [LOW] The raddle proposal spec's example cites a cost cell the report now leaves empty

**Location:** `contracts/specs/raddle-proposal-spec.md:163`

**Issue:** Raddle files each part as tapestry with the discussed flag set.
`runUsageRecord` then sets `stored_record` true (`internal/loomcli/sharedbootstrap.go:245`), and `costCellRecipe` (`internal/reportengine/cost.go:191`) moves the run into the jacquard cell.
The spec's worked example still rests the part's cost on `{"recipe": "tapestry", "profile": "standard", "stored_record": true}`, and its `cost_line` at line 156 names "the tapestry cell".
D9 always leaves that cell empty.
A raddle writer that copies the example cites a cell `lym report cost` never prints, which is the "too few runs" outcome D9's rationale aims to stop.
I lowered the lens's MEDIUM to LOW: the writer reads the report's real output, which shows the jacquard cell, and `raddleparser` does not check the cited cells against the report.

### [LOW] tokencount's wrapper scripts name the old default selection

**Location:** `tools/tokencount/tokencount.sh:13`

**Issue:** `countedRecipes` (`tools/tokencount/shed.go:145`) now holds tapestry, jacquard and darn, and the diff updated `main.go`'s doc and the tests to match.
The header comments of `tools/tokencount/tokencount.sh:13` and `tools/tokencount/tokencount.cmd:12` still say the tool counts "tapestry and darn runs".

### [LOW] The Merge danger blast radius names less than the diff changes

**Location:** `_lym/landing/summary.md:53`

**Issue:** The blast radius reads `report`.
The diff also changes three things outside the report:
- `childRecipeSupported` (`internal/battencli/wire.go:610`) admits a new child recipe and the batten refusal text changes;
- `arbiterRecipeDescription` (`internal/loomcli/arbiterprompt.go:49`) changes the text the arbiter stencil carries for a jacquard run;
- `countedRecipes` changes tokencount's default selection and its header and error text.

The two-way door holds: no record or board format another binary reads changes, no config meaning moves, nothing is deleted or pushed.
But the rubric counts a blast radius that names less than the diff can break as a finding.

## Rejected

- `internal/reportcli/cost.go:23` help omits that a discussed tapestry run groups under jacquard (lens:code-affected-set F2): rejected. The help says cells are per recipe, profile and stored-record flag, which still holds, since a cell's recipe is now the cell key's recipe. The remap belongs to the package doc, which the diff updated (`internal/reportengine/doc.go:165`).

## Holistic notes

These notes record the verdict on each focus directive. None is a finding.

- D8 in loomcli: every tapestry site the diff leaves in `arm.go`, `peers.go` and `wiring.go` is one of three kinds: a fallback for an empty, unknown or unseeded recipe, Record-Seed's deliberate re-seed to tapestry, or the `tapestry` config module.
  None is a closed list on a path a jacquard run walks.
- Raddle's part-recipe sites (`internal/loomcli/raddlecontext.go:115` and `internal/raddleparser/check.go:426`) choose the recipe a filed part takes.
  A jacquard run never walks them, so D8 does not reach them.
- Report consumers: `readLoomRecords`, the in-flight timing selection, `phaseMedians`, `phaseMedianRows` and the cost report's landed test all read jacquard correctly.
  `readDecisions` finds the decision record that Record-Seed writes into the discussion directory.
  A jacquard run re-seeded as tapestry is timed with tapestry's table, which covers every row.
- D9 bound: only the cell key's recipe changes.
  The sort, the fits, the minimum-runs note and the rendering all read the key, so they stay consistent.
- `arbiterRecipeDescription`: of the recipes with a PlanWrite row, only jacquard changes, because tapestry's expanded rows hold Discussion-Write.
  An empty or unknown recipe falls back to tapestry and reads "discussion".
- Commit trailers: no commit in the range needs a `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and none carries one.
