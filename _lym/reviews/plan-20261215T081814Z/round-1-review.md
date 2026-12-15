---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: consistency
    origin: lens:repo-invariants
    location: _lym/plan/06-retire-board-server.md#The verb
    summary: "Card 6 adds `lym board serve` to removedVerbs, but the header comment of internal/boardcli/serveopen.go still names that verb, and no card rewrites it, so the removed-verbs guard fails at finalize"
    fix: "In card 6, add the file self glyph `internal/boardcli/serveopen.go` to the **Edit:** list only if the gate admits it beside the member glyphs; otherwise add one sentence to its Intent under **The verb.**: the file's header comment names `lym board open` alone and no longer names `lym board serve`. Card 8's Intent then keeps changing only the file name the header opens with. Evidence: internal/boardcli/serveopen.go:1 reads `serveopen.go holds the operator verbs \"lym board serve\" and \"lym board open\"`; cmd/lym/removedverbs_test.go:70-80 scans every production .go file."
  - id: F2
    severity: MEDIUM
    class: decision
    origin: handler
    location: _lym/plan/00-overview.md#hub-board-package
    summary: The new package internal/hubboard is in neither the decision record's package list nor any Added after Discussion entry, so the decision record does not license cards 2, 3 and 6's use of it
    fix: "The run's parent either records an Added after Discussion entry in _lym/discussion/decision-record.md that licenses internal/hubboard as the home of a hub's board-config wiring, on the overview's rationale that boardcli imports viewcli for lym board open and viewcli needs the same wiring, or rules another home. The plan keeps cards 2, 3 and 6 as written once the entry stands."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/plan/02-hub-board-config.md#Create
    summary: "Card 2 types layoutseams.go and foreignhub.go as **Delete:** and their five functions as new **Create:** glyphs, while its Intent asks for a git mv that keeps their history; the typing and the Rename mechanic's rule 4 disagree"
    fix: "In card 2, drop the **Delete:** group and the five Create glyphs plan:internal/hubboard#setLayoutSeams, #setForeignHubSeams, #listedHub, #hubEntries and #hubPathOf. Add a **Move:** group listing `internal/boardcli/layoutseams.go` and `internal/boardcli/foreignhub.go`, as card 6 does for owneronly_windows_test.go. Keep `plan:internal/hubboard#Config` and `internal/hubboard/doc.go` under **Create:**. Checked with lym loom validate-plan --overlay, which reports no blocking finding."
  - id: F4
    severity: LOW
    class: scope
    origin: lens:guard-reach
    location: _lym/plan/10-cost-by-day.md#Intent
    summary: liveRuns names no outcome for a live slug with no records branch in src.Branches, or with no run record yet, both reachable for a Starting run, so such a run would silently drop from cost-live
    fix: "In card 10's Intent, after the sentence on liveRuns, state that a live slug with no branch in src.Branches, or whose branch holds no usage directory or no run record, adds no session and no finding, and stays a live run at zero known cost. In card 11's Intent, say that such a run's RunCost has no rows. Evidence: internal/hubview/runs.go:15-16 counts Starting as in flight; the fork read internal/gitrepo/blobread.go:181 returning nil for a missing directory, which the handler did not re-read."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:guard-reach
    location: _lym/plan/11-cost-per-run.md#Intent
    summary: A Landing or Cancelling run whose archive tag already exists is both a landed run of Runs and a live run of Live, so cost-landed and cost-live can both list it, while card 10 guards only the Days aggregate against that double source
    fix: "In card 11's Intent, state that a slug of CostOptions.Live whose archive tag is in the window is left out of Live, so the run shows once, under the landed runs. Add that case to TestComputeCostPerRun's live branch as a slug that also has a tag. Unverified: that no panel wants the run in both lists."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:guard-reach
    location: _lym/plan/05-open-at-a-layout.md#Intent
    summary: refuseLayout's new way forward names lym config view from the prime, but serveLayout and serveStylesheet also reach it in dev mode, where the layouts come from the dev directory's view.yaml
    fix: "In card 5's Intent, give refuseLayout the server's dev directory and say that in dev mode it names the dev directory's layouts file, as loadLayouts does (internal/hubview/pages.go:199-230), and `lym config view` from the prime otherwise."
  - id: F7
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/plan/12-cost-day-and-live-panels.md#Intent
    summary: cost-live draws one bar per live run, but card 12 gives those marks no <title>, while D14 asks that each chart mark carry a <title> tooltip
    fix: "In card 12's cost-live passage, state that each run's bar is SVG drawn in Go with a <title> holding the run and its known cost. Add the bar's title to TestCostPanels' live-order row."
  - id: F8
    severity: NIT
    class: consistency
    origin: lens:guard-reach
    location: _lym/plan/06-retire-board-server.md#The verb
    summary: The nil-location refusal kept for --board-path still says open needs the hub's board config, but after card 6 open calls viewcli.Open, which reads no boardcli config
    fix: "In card 6's Intent under **The verb.**, say that refuseBoardVerb's nil-location text names why the verb is refused now: `lym board open` opens the hub of a worktree, which --board-path does not resolve. Keep the refusal itself."
---

### [MEDIUM] The serveopen.go header still names `lym board serve`

**Location:** `_lym/plan/06-retire-board-server.md#The verb`

**Issue:** Card 6 adds `lym board serve` to `removedVerbs`, whose tree scan covers every production `.go` file (`cmd/lym/removedverbs_test.go:70-80`).
The header comment at `internal/boardcli/serveopen.go:1` names the verb.
Card 6 lists only that file's member glyphs, and card 8 changes only the file name the header opens with, so the text survives.
The guard runs only in the darn-guards, parent-align and finalize gates, so the plan's card gates pass and finalize fails.

### [MEDIUM] internal/hubboard has no licence in the decision record

**Location:** `_lym/plan/00-overview.md#hub-board-package`

**Issue:** The overview's `hub-board-package` decision says that the record's package list does not name `internal/hubboard`.
The decision record licensed one such addition, `internal/viewcli`, through an Added after Discussion entry, and it holds none for `hubboard`.
The rationale holds against the code: `go list -deps ./internal/viewcli` holds no `boardcli`, and card 6 makes `boardcli` import `viewcli`.
That makes this a ruling for the parent rather than a plan fix.

### [MEDIUM] Card 2 deletes and re-creates the files its Intent moves

**Location:** `_lym/plan/02-hub-board-config.md#Create`

**Issue:** The Intent says the two files move by `git mv` so their history stays, and that the five functions keep their bodies and names.
The typing says something else: it deletes the two files and creates five new glyphs.
The overview's Rename mechanic forbids writing a relocated file anew and deleting the original.
A `Move` group carries what the Intent describes.

### [LOW] Live runs with no branch or run record yet are unspecified

**Location:** `_lym/plan/10-cost-by-day.md#Intent`

**Issue:** `readCosts` passes every in-flight run as live, and `Starting` is one of `inFlightStates` (`internal/hubview/runs.go:15-16`).
Such a run may have no records branch, or no run record, yet.
Card 10 names a finding only for a directory that does not decode, so these runs have no stated outcome.

### [LOW] A landing run can be both landed and live

**Location:** `_lym/plan/11-cost-per-run.md#Intent`

**Issue:** `Landing` and `Cancelling` are in-flight states, and a landing run can already hold its archive tag.
Card 11 builds `Runs` from the tags and `Live` from `CostOptions.Live`, with no rule against one run standing in both lists.

### [LOW] refuseLayout's way forward is wrong in dev mode

**Location:** `_lym/plan/05-open-at-a-layout.md#Intent`

**Issue:** `serveLayout` and `serveStylesheet` call `refuseLayout` after `loadLayouts`.
In dev mode, `loadLayouts` reads the dev directory's layouts.
Card 5's new text sends a dev-mode reader to `lym config view` from the prime, which changes nothing there.

### [LOW] cost-live's bars carry no title

**Location:** `_lym/plan/12-cost-day-and-live-panels.md#Intent`

**Issue:** D14 says that charts are SVG drawn in Go, each mark with a `<title>` tooltip.
Card 12 gives `cost-daily`'s bars titles.
It draws `cost-live` as one line per run, longest bar first, and says nothing of a title on those bars.

### [NIT] The kept --board-path refusal names a reason that no longer holds

**Location:** `_lym/plan/06-retire-board-server.md#The verb`

**Issue:** `refuseBoardVerb`'s nil-location text says the verb needs the hub's board config.
After card 6, `open` runs `viewcli.Open`, which resolves the hub from the working directory and reads no `boardcli` config.

## Rejected

- repo-invariants F2, a `boardcli` bullet in `PATTERN-cli-cobra.md`'s package naming: `boardcli` already imports `gatecli`, `fabricengine` and others with no bullet, and no test holds that list complete. The lens's own text grants that the list makes no such claim, so a card that leaves it unchanged breaks no rule.

## Notes on the focus entries

Each focus entry was driven:

- **Cards 4 and 6 against boardserve.**
  - Each deleted test of `server_test.go`, `run_test.go`, `open_test.go` and `serveopts_test.go` has a stated home or a stated reason to drop.
  - The Windows harden test moves to `hubview`, whose `owneronly_windows.go` differs only in its package clause.
- **RoleBoardServer and the repository search.**
  - `RoleBoardServer` keeps its value, and `end_test.go`'s row stays.
  - Every other production or doc reference to `boardserve`, `lym board serve` or the served page is in a card's targets, except the header of F1.
  - The remaining mentions are dated research studies.
- **The import graph.** Neither `viewcli`, `reportcli` nor `boardengine` imports `boardcli` or `hubview` back, so cards 2, 3, 6 and 12 form no cycle.
- **The cost cards.**
  - Each claim about `ComputeCost`, `priceRun`, `sessionModels` and the test helpers matches the code. `tapestryRun` writes unstamped sessions, so `TestComputeCost` holds undated records.
  - The tier0 estimates sum to 1.7 seconds, as the overview states.
- **Card 9.**
  - The new `PATTERN.md` comes to 15561 bytes against the headroom of 15564.
  - The scan finds `http.Server` in `internal/hubview/run.go:157` alone once `boardserve` goes. The farm servers use `farmwire`'s mux, not `net/http`.
- **Card 4.** Every write method runs `checkExpected` inside the board's critical section, `MoveInQueue` included.
- **Card order.** No card uses what a later card creates.
- **Card 14 and config writes.**
  - Card 14 covers D18 and the acceptance criteria.
  - No card writes a hub-wide or `creel` config module; `internal/viewconfig/template.yaml` is the shipped template.
