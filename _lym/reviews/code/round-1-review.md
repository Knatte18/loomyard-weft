---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/reportengine/landed.go:105
    summary: "The board entry asks that --extract finish in seconds on a landed slug, but the change description measures 12.2 s and 41.6 s for two older derived slugs and leaves that cost on purpose"
    fix: "Leave the code in place; this is the run parent's ruling on whether the board entry's idea is met. Choice 1, accept the gap: the two slugs the board entry names are indexed and now list in 0.22 s and extract in 0.31 s, and the board-parse cost of an older derived slug's time join goes to a board note for a new task. Choice 2, build it: bound the time join's board read for a one-slug listing in readLandings (internal/reportengine/landings.go:163-172), or let the --extract path of internal/reportcli/landed.go skip the derived landing join, since ExtractLanded reads only LandedRun.TagCommit; either way the extract's reported run line loses or changes its landing commit, which the parent weighs."
  - id: F2
    severity: LOW
    class: consistency
    origin: handler
    location: internal/reportengine/landed.go:60
    summary: "ListLanded's doc says a one-slug listing reads no other tag, and doc.go and the change description say it reads only that slug's tags, but when the slug has a derived run Compute's selectRuns reads the seed and status of every tag committed from the floor on"
    fix: "In internal/reportengine/landed.go:60 replace \"and no other tag is read\" with a clause that holds: the listing reads no other tag's index row or kept records, and the landing join of a derived run of that slug reads the seed and status of every tag committed from the join's floor on. Make the same qualification in internal/reportengine/doc.go:209, after \"A listing of one slug reads only that slug's tags\", and in _lym/landing/summary.md, in the first bullet under What changed. The test row name at internal/reportengine/landed_test.go:107 holds as written, since that row's slug has no derived run."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/reportengine/report.go:65
    summary: "The docs of Compute, readLandings and selectRuns still state reads that joinOnly now skips: each run's sources, older board labels and the batten source"
    fix: "Add one clause per doc naming the joinOnly exception, as judgeFreshness's doc at internal/reportengine/landings.go:535 does. In internal/reportengine/report.go:65-67 Compute's doc: under Options.joinOnly it reads no run's sources past its seed and status. In internal/reportengine/landings.go:130 readLandings's doc: under Options.joinOnly a slug the board lacks at the start takes no older labels. In internal/reportengine/runs.go:142 selectRuns's doc: under Options.joinOnly batten is nil and no run's sources are read."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/reportengine/landed.go:156
    summary: "earliestLanding's doc claims the unbounded join maps no commit to the run before the floor, but the tree-match fallback of landingOfTask and a time-join window opened by an older untagged pair's checkpoint can each map an earlier commit"
    fix: "Qualify the doc of earliestLanding at internal/reportengine/landed.go:156-160 instead of changing the floor: state that the floor holds for a landing committed after its task commit, the task commit, a merge naming it or a later squash of its tree, and for a time-join window opened by a checkpoint of the run's own pair. The two cases it leaves out, an older parent-branch commit with the task commit's tree (internal/reportengine/landings.go:308-316) and a checkpoint of an earlier untagged pair of the slug (internal/reportengine/landings.go:415-417), are mis-joins of the unbounded join itself, so the bounded listing does not reproduce them."
---

### [MEDIUM] Older derived slugs still take tens of seconds

**Location:** `internal/reportengine/landed.go:105`

**Issue:** The board entry's idea is to make `--extract` finish in seconds on a landed slug.
The change does this for an indexed slug: 154.5 s drops to 0.22 s, and the extract takes 0.31 s.
Both slugs the board entry names are indexed.
The change description also measures 12.2 s for `agent-builds-trimpath` and 41.6 s for `drift-child-error-in-halt`, both derived.
Its "Design decisions" leaves that cost on purpose, to keep the one-slug listing in agreement with the listing of every slug.
No record entry settles whether tens of seconds meets "in seconds", so the ruling belongs to the parent.

### [LOW] "No other tag is read" is false when the slug has a derived run

**Location:** `internal/reportengine/landed.go:60`

**Issue:** `ListLanded` filters the tags it lists at `landed.go:71`.
When the slug has a derived run, it calls `Compute` with `Since` at the floor.
`selectRuns` (`runs.go:145-164`) then calls `readLoomRecords` on every archive tag committed from the floor on, whatever its slug.
The change description's own design decision says the window keeps every tag in it.
So the doc's "no other tag is read", `doc.go:209` and the summary's "reads only that slug's tags" hold only for a slug with no derived run.

### [LOW] Compute, readLandings and selectRuns docs omit the joinOnly exception

**Location:** `internal/reportengine/report.go:65`

**Issue:** The diff widens `joinOnly` to skip the batten index, `readSources` and `readOlderLabels`.
Only the `Options.joinOnly` field comment says so.
The docs of `Compute` (`report.go:65-67`), `readLandings` (`landings.go:127-130`) and `selectRuns` (`runs.go:140-142`) still state those reads unconditionally.
`judgeFreshness`'s doc names its own `joinOnly` exception.

### [LOW] earliestLanding's doc states its floor as absolute

**Location:** `internal/reportengine/landed.go:156`

**Issue:** `landingOfTask` falls back to the oldest chain commit whose tree equals the task commit's tree, with no time bound (`landings.go:308-316`).
`timeJoinOwners` bounds a tag's checkpoint only by the previous archive tag (`landings.go:415-417`).
So the unbounded join can map a commit before the floor in two narrow cases.
In both, that mapping is itself a mis-join, and the floor is sound for every landing that follows its task commit or its own pair's checkpoint.
The defect is the doc's absolute claim, not the floor.

## Rejected

- The code-correctness lens's fix for its second finding, moving the floor back to the newest checkpoint `timeJoinOwners` would pick: kept as a doc fix under F4 instead. That case maps a landing to an abandoned pair's window, and widening the floor to reproduce it would reintroduce cost to match a mis-join.
- My own check of `earliestLanding` swallowing a failed `Code.Log` of the task commit: not kept. `landingOfTask` already swallows the same error at `landings.go:308-311`, so the bounded and unbounded joins agree.
- My own check of the `readSources` refactor for non-join callers: findings order, `Sources`, `LLMSteps` (still reassigned by `readRounds` at `rounds.go:262`) and error returns are unchanged. No finding.
- My own check of `walkTagHistory`'s paging, a history of exactly one page included: it visits each commit once and ends where the old loop ended. No finding.
- My own check of the `Root-Cause:` trailer: it names the defect the diff removes, `Compute` run with a zero `Since` over every tag. The change description carries before and after figures. No finding.
