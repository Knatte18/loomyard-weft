---
verdict: BLOCKING
findings:
  - id: F1
    carries: F1
    origin: lens:bound-breaker
    severity: BLOCKING
    class: design
    location: _lym/discussion/decision-record.md#D5
    summary: "D5 lets the pair-scoped TestCreelCLI steps share one hub and daemon on hubgeom.CreelGeometry alone, but a daemon also carries per-rig start state and one journal id counter that steps assert literally, some steps need no daemon or change the hub's pairs and locks, and D5 leaves finding the rest to Plan"
    fix: "In D5's internal/creelcli bullet, replace the sentences 'The steps that touch only pair-scoped mail share one hub and its daemon, run in order, each on pair slugs of its own.' and 'The plan reads each subtest's setup to find any other step that changes hub-level state.' with the split below, and make the D5 acceptance criterion's internal/creelcli clause match it. State the premise: besides the paths hubgeom.CreelGeometry derives, a daemon carries what startDaemon hands creelengine.Run at start, the rig's fake delivery, daemon clock, bridge and parentLive (internal/creelcli/cli_test.go:411-441), and the journal's one id counter (internal/creelengine/fold.go:318, maxID++), so pair slugs separate none of it. State the rule: a step runs on the shared hub and daemon only when it asserts no literal message id and no empty log, sets no daemon start option, adds no pair, holds no hub lock and reads only fake delivery state of its own strands. Name the steps that keep a rig and hub of their own: the two no-daemon steps (cli_test.go:744-753, :1481-1491); the post --parent step, which adds pair b and asserts no posted event in the log (:780, :796); the tented post --parent step, which adds pair b and sets parentLive before its daemon starts (:823, :833); the run-relay post --parent step, which adds pair t and holds the dobby lock (:851, :864-873); the steps that plant journal records before the daemon starts, the carried entry (:1225-1236) and the inbound mail (:1284-1298), beside the malformed journal line D5 already names; and the hook-wait steps that assert ids 1 and 2 (:1444-1455, :1493-1527). Unverified: the other TestCreelCLI subtests were not each read in full. The writer reads each subtest's setup and records its placement in D5 itself, so no hub-level fact is left for Plan."
  - id: F2
    carries: F6
    origin: lens:existing-paths
    severity: MEDIUM
    class: design
    location: _lym/discussion/decision-record.md#D3
    summary: "D3 says the skip rows pin SetOwners's and commitBoardWriteAndPush's skip branches, but the BOARD_SKIP_PUSH case is a SetStatusPushed write through Board.writePushed's own branch, which no named row then holds, and D3 leaves unstated that the t.Setenv rows need a host flow whose top level is not parallel"
    fix: "In D3's internal/boardengine skip bullet, replace 'The branch they pin is the writers' own, as in SetOwners's cfg.SkipGit || cfg.SkipPush test (internal/boardengine/ownerset.go:190) and commitBoardWriteAndPush's (internal/boardengine/registrysetter.go:177).' with the following. The BOARD_SKIP_GIT row pins SetOwners's cfg.SkipGit || cfg.SkipPush branch (internal/boardengine/ownerset.go:190), stays a SetOwners call and is a row of the concurrent-writer flow. The BOARD_SKIP_PUSH row pins Board.writePushed's b.skipGit || b.skipPush branch (internal/boardengine/board.go:487), which Board.SetStatusPushed takes (board.go:435-436); it stays a SetStatusPushed call and is a row of the push and replay flow. Neither row reaches commitBoardWriteAndPush, which only the hold and registry writers call (holdwrite.go:89, registrysetter.go:160). Replace 'those rows run serially, since they set the process environment with t.Setenv, which a parallel test cannot' with: the top-level test of each flow that holds a skip row never calls t.Parallel, since t.Setenv panics under a parallel ancestor (statuspushed_integration_test.go:183); its other rows may still run as parallel subtests, and the skip rows run as serial subtests. Change the D3 acceptance criterion's admission of rows of a D5 flow to name these two flows for the two skip rows."
  - id: F3
    carries: F7
    origin: lens:bound-breaker
    severity: MEDIUM
    class: design
    location: _lym/discussion/decision-record.md#D4
    summary: "D4 deletes 'the two internal/creelcli rigs' without naming them, while the same Decision keeps the smoke helpers that the tier3 tests use unchanged, and one candidate, newSmokeHub, is such a helper"
    fix: "In D4, replace 'the two `internal/creelcli` rigs' with the builders the rig replaces: internal/creelcli/cli_test.go's newRig, newHookRig and addHub, whose hub copies move into each flow as D4's hub rule says. Add that newSmokeHub (internal/creelcli/smoke_helpers_test.go:49) and newBrokerHub (internal/creelcli/smoke_broker_test.go:121) stay. The tier3 smoke_llm_test.go and the tier2 smoke_tmux_test.go build on newSmokeHub. newBrokerHub builds on newSmokeHub (smoke_broker_test.go:158) and serves TestSmokeTentedCallerReachesTheHostOnlyThroughTheBroker, which D5 keeps. Change the D4 acceptance criterion's 'the per-file builders D4 names are gone' to match. Unverified: whether delivery_test.go's newStubbedDelivery (delivery_test.go:187) is a builder the rig should replace; it builds no hub itself and takes a *hubforge.Hub."
prior:
  - id: F1
    status: open
    answer: The fix replaced the per-step daemon claim, but the shared-daemon split it installed breaks steps on state CreelGeometry does not derive, and it kept the hand-off to Plan; carried as F1.
  - id: F2
    status: resolved
  - id: F3
    status: resolved
  - id: F4
    status: resolved
  - id: F5
    status: resolved
  - id: F6
    status: open
    answer: The fix cited commitBoardWriteAndPush, which neither skip case reaches; the BOARD_SKIP_PUSH case takes Board.writePushed's branch at board.go:487. Carried as F2.
  - id: F7
    status: open
    answer: D4 now keeps the smoke helpers unchanged, but its unchanged sentence deleting 'the two internal/creelcli rigs' names no rig and can be read as deleting newSmokeHub. Carried as F3.
  - id: F8
    status: resolved
  - id: F9
    status: resolved
  - id: F10
    status: resolved
  - id: F11
    status: resolved
  - id: F12
    status: resolved
  - id: F13
    status: resolved
  - id: F14
    status: resolved
  - id: F15
    status: resolved
---

### [BLOCKING] D5's shared creelcli hub breaks steps that read daemon-wide state

**Location:** `_lym/discussion/decision-record.md#D5`

**Issue:** D5 lets the pair-scoped steps share one hub and daemon because `hubgeom.CreelGeometry` derives the socket, journal, lock, daemon log and flag directory from the hub path.
A daemon carries more than that.
`startDaemon` hands `creelengine.Run` the rig's fake delivery, daemon clock, bridge and `parentLive` at start (`internal/creelcli/cli_test.go:411-441`).
Message ids come from one journal-wide counter (`internal/creelengine/fold.go:318`).
Separate pair slugs isolate none of this.
Several steps break on a shared daemon:

- the hook-wait steps assert `hookLine(1, …)` and `log --id 1` (`cli_test.go:1452-1455`);
- the superseded step asserts ids 1 and 2 (`:1522`);
- the post `--parent` step asserts the log holds no posted event (`:796`);
- the tented step sets `parentLive` before its daemon starts (`:833`);
- two steps add pair `b` to the hub (`:780`, `:823`);
- the run-relay step holds the hub's dobby lock (`:864-873`);
- two steps need no daemon on the socket at all (`:744-753`, `:1481-1491`);
- two steps plant journal records before the daemon starts (`:1232`, `:1294-1295`).

D5 also leaves the search for the rest to Plan ("The plan reads each subtest's setup…"), which the rubric counts as a deferred research question.

### [MEDIUM] D3's skip-push row names a branch its case never reaches

**Location:** `_lym/discussion/decision-record.md#D3`

**Issue:** D3 cites `SetOwners`'s branch (`ownerset.go:190`) and `commitBoardWriteAndPush`'s (`registrysetter.go:177`).
The `BOARD_SKIP_PUSH` case calls `Board.SetStatusPushed` (`statuspushed_integration_test.go:211-228`), which goes through `Board.writePushed`'s own skip branch (`board.go:487`).
Only the hold and registry writers call `commitBoardWriteAndPush` (`holdwrite.go:89`, `registrysetter.go:160`).
A plan that follows D3's citation and builds the row on a hold or registry write leaves `writePushed`'s skip branch with no holder, and D8's map would still list the row as held.
D3 also says the rows "run serially" but never says the host flow's top level must not call `t.Parallel`.
Today's writer tests call it (`statuspushed_integration_test.go:64`, `:107`), and `t.Setenv` panics under a parallel ancestor (`:183`).

### [MEDIUM] D4 deletes two creelcli rigs it does not name

**Location:** `_lym/discussion/decision-record.md#D4`

**Issue:** `internal/creelcli` has these builders:

- `newRig`, `newHookRig` and `addHub` (`cli_test.go:182`, `:361`, `:390`);
- `newSmokeHub` (`smoke_helpers_test.go:49`);
- `newBrokerHub` (`smoke_broker_test.go:121`), which builds on `newSmokeHub` (`:158`).

D4 keeps the smoke helpers that the tier3 `smoke_llm_test.go` uses unchanged, `newSmokeHub` among them (`smoke_llm_test.go:35`, `:427`).
The same Decision then deletes "the two `internal/creelcli` rigs".
Read as `rig` plus `smokeHub`, the Decision contradicts itself.
Read as `rig` plus `brokerHub`, one in-process tier1 rig has to replace a tier2 builder that uses a built binary and tmux, for a test D5 keeps.

## Focus verdicts

- D5 and `CreelGeometry`: see F1. Each `hubs` step keeps a fresh registry (`newRig`'s `registryDir`, `cli_test.go:378`), and the cross-hub step copies a second hub as `addHub` does, so both splits hold.
  The daemon-log truncation uses only a temp directory (`:1889-1893`), so it holds too.
- D4 test packages: every `internal/creelcli` test file is `package creelcli`, as D4 says.
  Moving boardengine's internal tier1 tests to the external package needs `export_test.go` re-exports of `holdSetterBeforePushHooks`, `statusText`, `boardWriteCommitMessage`, `renderManifestFile`, `swapLockSuffix` and `writeLockFile`.
  The test-only file allows those without the exported-API change D2 forbids, so no finding.
  On the smoke support, see F3.
- D7 caps: after the cut, each capped directory still holds builder sites.
  - `internal/boardengine` keeps its flows.
  - `internal/boardcli` keeps 5 sites, in the integration tests behind `TestBoardOpen_StartsTheServerFromThePrimeAndReusesIt`, `TestListedAccountCells` and `TestTriageStart`, which D5 keeps.
  - `internal/creelcli` keeps `cli_test.go` and the broker smoke files.
  - `boardtest`'s only site is `boardtest/sync_test.go`, so dropping its cap is right.
- D6 and D8 holders: see F2 for the skip branches. The other deletions are bounded by D8's per-case map.
- D3 families: each named function exists at its cited site.
  The folds are already pure.
  `loopWait` and `operatorMentions.due` have no direct test today.
  `internal/creelcli` alone needs only a fold, since `claimFor` (`cli.go:227-234`) has no branch.

## Rejected

- D7's bound lists only some of the git paths the cap misses (`gitexec.RunGit` in `sync_integration_test.go`, raw git in `boardcli/verbs_test.go:684`, `lymbin` binaries), and D8's figure is a one-time reading (bound-breaker LOW, walkthrough W5, interactions F-D). Rejected for three reasons. The bound also names each package's cost baseline, which PATTERN-test-speed keeps per tier as a standing bound. The rubric's Do-not-flag list excludes the missing items as call-site enumeration. The incremental round admits only BLOCKING new findings, and F8 is resolved.
- D3's acceptance criterion accepts a fold "recorded as folded, with the reason" (interactions F-E). Rejected because it is a new LOW finding in an incremental round.
- The `seam` overrides under one shared rig (existing-paths). This is not a separate defect: once F1's split gives each step that overrides `seam` its own rig, `newRig`'s cleanup restores it.
