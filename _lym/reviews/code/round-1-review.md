---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/viewcli/records.go#readRecords
    summary: Record keys and the round filename shape are retyped as literals instead of coming from their owners, against PATTERN-sole-parsers and PATTERN-code-conventions.
    fix: "In internal/viewcli/records.go, stop writing the record names `discussion/decision-record.md`, `discussion/support-log.md`, `landing/summary.md`, `plan`, `parts`, `friction` and `reviews/<subdir>` as literals. Derive each record's Name from the path its owner returns (`loomengine.DiscussionDecisionRecord`, `loomengine.DiscussionSupportLog`, `summaryparser.Path(loomengine.LandingDir(pair))`, `planparser.PlanDir`, `partsparser.Dir`, `loomengine.LoomFrictionDir`, `loomengine.LoomReviewsDir`): take `filepath.Rel(filepath.Join(pair.AnchorPath(), lymdirs.LymDirName), path)` and pass it through `filepath.ToSlash`. Do this for written records and for those not written yet. `lymdirs.LymDirName` is exported from internal/lymdirs/dirs.go. Delete the `reviewRoundFile` regex and match round files with `shedadapters.ParseRoundReviewName` (internal/shedadapters/burler.go), which also refuses round 0 and zero-padded tokens. internal/shedadapters does not depend on internal/viewcli or internal/hubview (checked with go list -deps), so the import makes no cycle. The tests that pin the URLs (`/h/aa/r/alpha/discussion/decision-record.md` and the tier1 test's record link) keep their expected values, since the derived names are the same."
  - id: F2
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/hubview/runrows.go#runActions
    summary: Of R8's state rule (a button whose verb the run's state refuses is disabled, with the refusal as its tooltip), only resume is built; goto stays enabled on a running run, which the verb refuses, and cancel on a cancelling run.
    fix: "Add a refusal per action to `runActionsView`, beside `ResumeRefusal`, and use it in templates/runrows.html's `run-actions` define as the `disabled title` of each button. Compute the refusals in internal/viewcli/runs.go `readRuns` beside `ResumeRefusal`, carried on HubRun. For goto: refuse a run whose state is neither halted nor paused, with the reason the goto verb's help gives (it refuses a running run and moves a run only back). For cancel: refuse a run already cancelling. For pause and decision, read the state each verb refuses in internal/shedverbs/pause.go and in internal/loomcli/decisioncmd.go, and add a refusal only where the verb refuses. The exact state rules of pause, decision add and batten cancel (internal/battencli/cancelcmd.go) are unverified: the fixer reads each before writing its refusal. Add one row per new refusal to TestRunsPanels' `RowsShowTheStripEachRowReachedAndTheActions` case, or to a run in `runsTestRuns`."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/hubview/runhalts.go#runHalts
    summary: A resumed halt shows as open for as long as the resumed call runs, because the resume label lands only on the next non-skipped history entry; a halt followed by a skipped entry reads as went on.
    fix: "Pass the run to runHalts, not only its history. When choosing the entry that ends a halt, skip entries whose Outcome is `shedengine.OutcomeSkipped`, and take By from the first entry after them. A halt with no ending entry is `Open` only when it is the run's last halt and `run.State == runfsm.Halted`. Otherwise it ended with a resume that has not written its entry yet: set Ended to \"resumed\" and Open to false. The cause is in internal/shedengine/persist.go persistMarked, which keeps PendingBy until the next non-skipped entry. Extend TestRunsPanels' `HaltsShowNewestFirstWithHowEachEnded` case with a running run whose last history entry is a halt, and expect it not to show `open`."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/hubview/runspanel.go#runsPageURL
    summary: The H1 count links and the A4/A6 run links always point at the fixed layout segment `runs`, so on a hub whose own view.layouts has no such layout they answer 404 no such layout, and docs/hub-view.md does not say so.
    fix: "Make runsPageURL's callers, readHubBlock in hubspanel.go (header counts) and the inbox panel's Render in inbox.go (RunURL), leave the URL empty when the hub's layouts hold no layout that `findLayout(cfg, runsLayoutSegment)` finds. header.html and inbox.html then render plain text for an empty URL; inbox.html already does, and header.html needs `{{if .URL}}<a ...>{{else}}<span ...>{{end}}`. Add one line under docs/hub-view.md's Header section saying that the links go to the `Runs` layout and stay plain text on a hub whose layouts have none. Unverified: whether the header and inbox renderers can reach the hub's loaded view config. It is read by `loadLayouts` in pages.go from `Hub.ConfigDirs`. If they cannot, pass whether the Runs layout exists through PanelRequest and the header's page data."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/hubview/actions.go#checkRunAction
    summary: checkRunAction runs spec.args before actionDir, so pause or goto posted for a run with no local task worktree is refused as the recipe has no row, not with the worktree refusal and its way forward.
    fix: In internal/hubview/actions.go checkRunAction, move the `actionDir(hub, spec, slug)` call and its error return above the `spec.args(item, form)` call. Add a TestCheckRunAction row that posts run-goto for a run with no worktree, from a hub whose WorktreeOf returns false, and expect `is not on this machine`.
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/hubview/runrows.go#runActions
    summary: runActions reads an empty Rows as no task worktree here, but readRecipe also returns no rows when the worktree is present and its seed or recipe does not read, so the tooltip names the wrong cause.
    fix: "Add a `WorktreeHere bool` field to HubRun in internal/hubview/runs.go, set it in internal/viewcli/runs.go readRuns where `pairOf(prime, slug) != nil`, and set RowsRefusal in runActions from `!run.WorktreeHere`. When the worktree is here but Rows is empty, set RowsRefusal to a refusal saying the run's recipe rows do not read on this machine, and leave cancel enabled as now."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/hubview/runhalts.go#runHalts
    summary: "The time after \"resumed by X\" or \"went on\" is next.At, the end of the following call, not when the run went on; the test pins that end time."
    fix: "In runHalts, take the time from `cmp.Or(parseStamp(next.StartedAt), parseStamp(next.At))` instead of `parseStamp(next.At)`. In runspanel_test.go `HaltsShowNewestFirstWithHowEachEnded`, change the resumed line's expected time from `inboxTestNow.Add(-time.Hour)` to `inboxTestNow.Add(-80 * time.Minute)`, the fixture's StartedAt of the resumed Weave entry."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/viewcli/doc.go:7
    summary: The viewcli package doc still lists only a run's state, row, halt, asks, notices, pull request and asking sessions, not the history, recipe, beam, resume refusal or the per-run records reader the diff adds.
    fix: "In internal/viewcli/doc.go, extend the reader sentence to name the run's history, recipe and its rows, beam and the act rule's refusal of a resume. Add one line saying each hub also carries a reader of a run's tracked records, read from its task worktree."
  - id: F9
    severity: LOW
    class: design
    origin: handler
    location: internal/viewcli/records.go#markdownFiles
    summary: The records reader lists a symlinked .md entry, and the decision record, support log and summary through os.Stat, so the record route reads whatever file a link in the task worktree's _lym points at, outside the worktree.
    fix: "In internal/viewcli/records.go, skip a directory entry whose `entry.Type()&fs.ModeSymlink != 0` in markdownFiles and reviewRecords. In `single`, use `os.Lstat` and treat a symlink as not written. The record route then serves only regular files the run wrote under its `_lym` directory."
  - id: F10
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:9
    summary: The change description says goldmark was an indirect dependency at v1.4.13, but the merge base's go.mod and go.sum name no goldmark at all.
    fix: "In _lym/landing/summary.md line 9, replace the sentence with: goldmark becomes a new direct module dependency, v1.8.7."
---

### [BLOCKING] Record keys and round file names retyped instead of taken from their owners

**Location:** `internal/viewcli/records.go#readRecords`

**Issue:** `readRecords` keys records by literals such as `landing/summary.md` and `discussion/decision-record.md`, and `reviewRecords` matches round files with its own regex.
Under PATTERN-sole-parsers, `internal/summaryparser` is the sole declarer of the summary's filename (`FileName`).
`internal/loomengine` owns the discussion, landing and reviews paths.
`shedadapters.ParseRoundReviewName` owns the round filename shape, and the regex accepts round 0 and zero-padded tokens, which that parser refuses.
PATTERN-code-conventions requires a name or path that can go stale to be one named constant.
A listed constraint was broken, so the finding is BLOCKING.

### [MEDIUM] R8 disables only resume by the run's state

**Location:** `internal/hubview/runrows.go#runActions`

**Issue:** The spec's R8 says a button whose verb the run's state refuses is disabled, with the refusal as its tooltip.
The panel computes such a refusal for `resume` alone.
`goto` is offered on a running run, which the goto verb refuses (`internal/loomcli/cli.go`, Goto help), and `cancel` stays enabled on a cancelling run.

### [MEDIUM] A resumed halt reads as open while the resumed call runs

**Location:** `internal/hubview/runhalts.go#runHalts`

**Issue:** `persistMarked` in `internal/shedengine/persist.go` keeps the resume label pending until the next entry that is not a skip.
Until that entry is written, the halt has no following entry, so `runHalts` marks it open while the run is running again.
A halt followed by a skipped entry shows `went on`, without who resumed it.

### [MEDIUM] H1, A4 and A6 links are dead on a hub with no Runs layout

**Location:** `internal/hubview/runspanel.go#runsPageURL`

**Issue:** The links always target `/l/runs`.
A hub that sets its own `view.layouts` without that layout gets `refuseLayout`'s 404 (`internal/hubview/pages.go`, `serveLayout`).
The change description itself says such a hub keeps its own list, and docs/hub-view.md does not say what happens there.

### [LOW] A run action refuses for the wrong cause when the worktree is absent

**Location:** `internal/hubview/actions.go#checkRunAction`

**Issue:** `spec.args` runs before `actionDir`, so `pauseArgs` and `gotoArgs` refuse first, against the empty rows of a run with no local worktree.
The refusal then says the recipe has no row, not that the worktree is elsewhere.

### [LOW] Empty rows are read as an absent worktree

**Location:** `internal/hubview/runrows.go#runActions`

**Issue:** `readRecipe` returns no rows when the seed or recipe does not read, even with the worktree present.
The disabled buttons then show the worktree-absent refusal, which names the wrong cause and the wrong way forward.

### [LOW] A halt's end time is the next call's end

**Location:** `internal/hubview/runhalts.go#runHalts`

**Issue:** The `resumed` and `went on` times use `next.At`, which is when the following call ended, not when it started.
The test pins that value.

### [LOW] viewcli package doc is stale

**Location:** `internal/viewcli/doc.go:7`

**Issue:** The package doc's account of what a hub's reader reads predates the history, recipe, beam, resume refusal and records reader the diff adds.

### [LOW] Symlinked records are served

**Location:** `internal/viewcli/records.go#markdownFiles`

**Issue:** `os.ReadDir` entries that are symlinks pass the `IsDir` check, and `os.Stat` follows links.
The record route then reads the link's target with `os.ReadFile`, which may lie outside the task worktree.
Only the operator's browser sees the result, so the severity is low.

### [LOW] Change description misstates goldmark's prior status

**Location:** `_lym/landing/summary.md:9`

**Issue:** The merge base's `go.mod` and `go.sum` hold no goldmark line, so goldmark is a new dependency, not a promoted indirect one.

## Rejected

- The parts directory lists only its top-level markdown files, not the part plans in its subdirectories. The spec's R5 names the plan and its parts without asking for each part's plan, so I raise no finding.
- The resume refusal reads local records where `lym loom resume` reads after a pull. It uses the verb's own aside (`ShedPause`), and the verb still judges for itself, so the panel only approximates. That is no defect.
- The merge-danger call of `two-way` with blast radius `hubview` holds: no record format, config meaning or outward push changes.
  The shipped view template only adds a layout.

## Focus departures

- "D14 and the Goal against the diff: ... whether filters, sort and selection survive the five-second refresh." I confirmed that `serveLayout` passes the page query to each panel and that the run list's links push the URL. I did not trace htmx's refresh against a form holding a picked value in the run-rows actions, so the busy and refresh interaction of that form is unverified.
