---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: scope
    origin: handler
    location: _lym/plan/07-hubview-action-runner.md:76
    summary: "Card 7's A1 actions are resume, cancel and decision for every operator halt, but the spec D11 follows names circling continue and circling accept for a review escalation and goto with a row picker, so a review-escalation halt gets no settling action that works"
    fix: "In card 7's action table add three rows that run in the run's task worktree under the run's slug: `circling-continue` (`loom circling continue --why <why>`), `circling-accept` (`loom circling accept --why <why>`) and `goto` (`loom goto --to <row>`, the row checked by `checkAction` against the rows of the run's recipe, as D9's `a row of the run's recipe` asks). In the inbox bullet (line 129), offer an A1 item circling continue and circling accept when its halt's class is `stopclass.ClassReviewEscalation` and resume otherwise, plus goto with a row picker, as `docs/design/gui/spec.md` A1 says. `cancel` and `decision` may stay, since D9's Bound names `decision add --by operator` and the halt-settling verbs. Add a `checkAction` refusal line for a row the recipe lacks. Extend `TestInboxPanel`'s new subtest so the halts it checks include one review escalation, which wants the circling forms in place of resume. Unverified: the circling verbs' caller check for the operator's unnamed shell (`loomcli/circling.go` help says they take any caller but the arbiter as the run's parent) and goto's `--why` flag, which I did not read."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:guard-reach
    location: _lym/plan/07-hubview-action-runner.md:107
    summary: "Nothing on the server refuses a second action on an item or switch whose child still runs; disabled forms are page state only, so a stale page, a double click or a hand-posted form starts a second child that replaces the flight and leaves the first child with no end action, holding the re-exec and idle exit"
    fix: "In card 7, make `checkAction`, or `Server.runAction` under the lifecycle lock, refuse an action on an item whose flight has not ended with 422 `the action <action> of this item still runs (pid <pid>); end it with the end action, or wait for its outcome at the next refresh`, and state that a flight is replaced only once it has ended. In card 8, give `serveAutonomy` the same refusal while the autonomy write's child runs, naming its pid. Add one row to `TestViewActions_CheckTheirArgumentsAndKeepTheVerbsRefusal`, or to card 9's hung-child step: a second post for the item while its child runs answers 422 and starts no child."
  - id: F3
    severity: BLOCKING
    class: design
    origin: handler
    location: _lym/plan/07-hubview-action-runner.md:111
    summary: "Card 7 keeps ended outcomes in State.Outcomes across a re-exec but gives the new server no way to load them, since flights live in memory and ServerConfig gains only the OutcomesChanged writer, so D1's criterion that the child's refusal still shows after the re-exec, which card 8's test asserts, has no mechanism"
    fix: "In card 7, add `Outcomes []ActionOutcome` to `ServerConfig` (already an Edit target), which `Run` fills from the starting state's kept outcomes, and have `NewServer` seed each item's ended flight from them, so `PanelRequest.Flights` reports the kept refusal after a re-exec. Write the outcome to the state record before the flight's `lifecycle` entry ends, so a re-exec the end lets through never runs ahead of the write. In `TestRun`'s first subtest, also want a panel request of the kept-identity server to report the previous record's outcome."
  - id: F4
    severity: BLOCKING
    class: design
    origin: handler
    location: _lym/plan/11-hubview-dev-mode.md:84
    summary: "Card 11 has a dev-mode Run listen on a free port other than State.Port and record it only in DevPorts, so a dev-mode re-exec moves to a new port, against D1's keeping the port it serves on, and the card never says where lym view open and the launcher read a running dev server's port, since handHub and WriteLauncher read State.Port"
    fix: "In card 11, state the dev-mode port rule whole: a fresh dev-mode serve binds a free port outside `State.Port` and records it in `DevPorts`; a re-exec (`KeepIdentity`) of a dev-mode server binds the port it served on; and the record names the running server's own port in one field that `handHub`, `WriteLauncher` and `runningState` read, either `State.Port` with a separate field for the port of a server without dev mode, or a new field for the dev server's port. Add `internal/hubview#listenLoopback` to card 11's Edit list if it changes. Add to `TestRun` a dev-mode re-exec that keeps its port."
  - id: F5
    severity: BLOCKING
    class: design
    origin: handler
    location: _lym/plan/00-overview.md:39
    summary: "The shared test decision, and cards 8 and 9 that apply it, make a lym config child refuse by writing bytes that do not parse as YAML over shuttle.yaml and gate.yaml, so a viewcli test edits another module's config file, which PATTERN-test-stand-ins forbids"
    fix: "Rewrite the overview's `Tests that hold a child in flight` decision, card 8's D1 child-in-flight step (line 86) and card 9's D9 step (line 82): instead of writing bytes over the hub file, make it unreadable with `permkit.Chmod(t, path, 0)` before freeing the board write lock, and restore its mode with `permkit.Chmod` where the test restores the config. Under the lock, `writeHubWide` reads the file through `snapshotFile` (`internal/configcli/hubwide.go:387-395`), whose read error becomes the write's refusal. PATTERN-test-stand-ins lets a test make another module's file unreadable, since that writes no content. Drop the sentence about a file that parses but does not load. Unverified: that no read of the file before the lock wait refuses first in a way the tests' refusal assertions do not expect, and that the gate runs these tests as a user that `0` permissions deny."
  - id: F6
    severity: BLOCKING
    class: design
    origin: handler
    location: _lym/plan/09-hubview-farm-panel.md:79
    summary: "Card 9's tier1 test hand-writes farm-machines/septim-2222/machine.json, a record gatecli alone writes, which is a stand-in for another module's record under PATTERN-test-stand-ins; gatecli's own tests may write it, a viewcli test may not"
    fix: "In card 9's test, have the record left by the real verb: enable the farm (`lym config gate --set farm.enabled=true` from the prime) and run `lym gate farm pair --ssh ssh://lymfarm@127.0.0.1:<free port>` from the prime, as `internal/gatecli/pair_integration_linux_test.go:559-567` does, where nothing answering on the port still leaves the machine record; name the farm machine row by the name that pairing gives. If the test needs gatecli's `sshHome` helper, move it into a kit under `internal/testkit/` and add that kit to card 9's targets. Unverified: what `sshHome` writes and whether pairing starts a detached listener the test must end in its cleanup."
  - id: F7
    severity: BLOCKING
    class: scope
    origin: lens:repo-invariants
    location: _lym/plan/09-hubview-farm-panel.md:16
    summary: "Card 9 registers farm in panels(), so validateLayout's unknown-panel refusal lists farm, gate-runs, hubs, inbox, and TestValidateLayouts's UnknownPanel row, which wants the text one of gate-runs, hubs, inbox, fails; card 9 does not list the test"
    fix: "Add `internal/hubview#TestValidateLayouts` under card 9's `**Edit:**`, and say in its Tests list that the `UnknownPanel` row's expected text becomes `one of: farm, gate-runs, hubs, inbox` (`internal/hubview/layout_test.go:50`). Checked with `lym loom validate-plan --overlay`: no new blocking finding."
  - id: F8
    severity: BLOCKING
    class: consistency
    origin: lens:affected-set
    location: _lym/plan/07-hubview-action-runner.md:123
    summary: "Card 7 has watchServer, once ctx ends, call check with stopped only at each wake of the base interval, but TestRun's startRun cleanup cancels ctx and waits for Run with no deadline over a fake clock that fires only when a test wakes it, so every TestRun subtest that ends with the server running hangs"
    fix: "In card 7, have `watchServer` call `check(…, stopped)` at once when `ctx` ends and wait for the base interval only while that check reports actions in flight, so a stop with nothing in flight returns `exitStopped` with no wake. Add to `TestRun` one step: a stop with nothing in flight returns without a clock wake (`internal/hubview/run_test.go:103-128`)."
  - id: F9
    severity: MEDIUM
    class: scope
    origin: handler
    location: _lym/plan/07-hubview-action-runner.md:101
    summary: "D9 drops every lym session variable from the child, but card 7 names a fixed sessionEnvNames list with no repository search behind it, and a search finds variables lym sets on a session, a tented session or a gate run that the list leaves out"
    fix: "In card 7, name the search that finds the set (`grep -rhoE '\"LYM_[A-Z0-9_]+\"' internal cmd --include=*.go`, then each name's setter), and add to `sessionEnvNames` the ones it finds that the list lacks: `tenting.WorktreeEnv`, `tenting.GitShimDirEnv` and `tenting.CodeStoreEnv`, which a tented session gets (`internal/shuttleengine/tentaccount.go:218-225`); `tenting.ConfigDirEnv` (`internal/tenting/tenting.go:63`); `gaterun.EnclosingGateEnv` (`internal/gaterun/watchdog.go:25`); and every variable with the `LYM_GATE_CHILD_` prefix (`internal/gaterun/child.go:27`), dropped by prefix. Of these, only `tenting.WorktreeEnv` and the tenting names are exported, as far as I read; the prefix constant `childMarkerPrefix` is unexported, so dropping by prefix needs an export from `gaterun` or a reason to leave it."
  - id: F10
    severity: MEDIUM
    class: scope
    origin: handler
    location: _lym/plan/07-hubview-action-runner.md:97
    summary: "Card 7's A3 answer form takes one finding with no severity, but the spec D11 follows asks for a form of one or more findings, each a change with a severity, and the verb's findings file takes a severity per finding"
    fix: "In card 7, let the A3 findings form hold one or more findings, each a `change` text and a `severity` picked from BLOCKING, MEDIUM, LOW and NIT, checked by `checkAction`; write them as the `findings` list of `change` and `severity` items that `lym loom parent-review answer --findings-file` reads (its help: `internal/loomcli/parentreview.go` answer Long text). Add one row to `TestInboxPanel`'s new subtest for a second finding field."
  - id: F11
    severity: MEDIUM
    class: consistency
    origin: lens:guard-reach
    location: _lym/plan/11-hubview-dev-mode.md:80
    summary: "Card 11 keeps startingState's unconditional drop of dev-marked hub paths, so a dev-mode server's re-exec and a fresh dev serve also drop the paths it took through /hubs, while D1 and D15 drop them only for a serve without --dev"
    fix: "In card 11, make `startingState` drop the paths marked `Dev` only when `Options.DevDir` is empty, and keep them, marks included, for a dev-mode serve and its re-exec (`internal/hubview/run.go:200-203`). Add the dev-mode case to `TestRun`'s first subtest: a previous record with a `Dev` path keeps it when the new serve's `DevDir` is set."
  - id: F12
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/plan/09-hubview-farm-panel.md:69
    summary: "Card 7 keys a flight by the item's kind, slug and ask, and card 8 names the tenting switch's key, but card 9 never says which item key the farm switch, the placement picker and each machine row's throttle switch run their flights and end action under"
    fix: "In card 9, name one item key per switch, with a key per farm machine for the throttle switch, such as `farm`, `placement` and `throttle:<machine>`, as card 8 names the header's key, and say that `/end` and `PanelRequest.Flights` take those keys."
  - id: F13
    severity: MEDIUM
    class: scope
    origin: handler
    location: _lym/plan/09-hubview-farm-panel.md:79
    summary: "The tier1 tests of cards 8 and 9 have the server's lym config children write hubforge hub config with no FABRIC_SKIP_PUSH or BOARD_SKIP_GIT in their environment, so each write starts detached pushers that outlive the test, as the autonomy test card 3 moves says of the same writes"
    fix: "In card 7, say that `startBuiltServer` passes `FABRIC_SKIP_PUSH=1` and `BOARD_SKIP_GIT=1` in the server's environment, which `childEnv` keeps since they are no session variables, as `internal/beamcli/autonomytoggle_integration_test.go:30-32` does for the same `lym config` children; cards 8 and 9 then inherit it. Unverified: that card 8's assertion on the hub's event record still holds with `BOARD_SKIP_GIT=1`; if it does not, keep only `FABRIC_SKIP_PUSH=1` and end what the board's write starts in the test's cleanup."
  - id: F14
    severity: LOW
    class: consistency
    origin: lens:guard-reach
    location: _lym/plan/07-hubview-action-runner.md:92
    summary: "checkAction admits any open ask, but parent-review answer answers only the run's latest ask, so an answer form on an older open ask passes the check and always meets the verb's refusal; card 7's tier1 test leans on that to get a verb refusal"
    fix: "In card 7, check an `answer`'s ask against the run's latest open ask, and offer the answer form only on that item. In `TestViewActions_CheckTheirArgumentsAndKeepTheVerbsRefusal`, take the verb's refusal under a staying item from the `decision` action on the run halted at Code-Review, which `lym loom decision add` refuses there (its help: from the first Code-Review round until Finalize only a bug's No test seam or No bug fixed entry is taken). Unverified: the exact refusal that verb gives in the seeded hub, which the test reads only as the verb's refusal."
  - id: F15
    severity: LOW
    class: consistency
    origin: lens:guard-reach
    location: _lym/plan/10-hubview-runs-owned-elsewhere.md:39
    summary: "Card 10 says every action of a run owned elsewhere meets the owner's refusal, but the same card stops reading its asks and pull request, so an answer or pr-continue post meets card 7's no-item refusal first"
    fix: "In card 10, narrow the sentence to the actions of the run's halt item (resume, cancel, decision and the rows F1 adds), and say that an ask or pull-request action of such a run meets the no-item refusal, since the view reads neither for it."
  - id: F16
    severity: LOW
    class: scope
    origin: handler
    location: _lym/plan/10-hubview-runs-owned-elsewhere.md:34
    summary: "Card 10 shows a run owned elsewhere from its pushed records only, as D3 asks, but readRuns still reads its dobby notices from this machine's notice episode file, and the listing's ChildLanding and park mark still come from the local child it replaces"
    fix: "In card 10, skip the `dobbyengine.LiveNotices` read for a run owned elsewhere (`internal/viewcli/runs.go:93-95`), and say that `ChildLanding` and `ParkedAt`, which `pairteardown`'s listing derives from the local child (`internal/pairteardown/runread.go:283-305`), are taken from the pushed child too or are not read for such a run."
  - id: F17
    severity: LOW
    class: consistency
    origin: lens:guard-reach
    location: _lym/plan/07-hubview-action-runner.md:121
    summary: "Once Replaced has marked the server closing, the binary can return to its start identity, CheckWith then execs nothing, and card 7 names no exit for a closing server with nothing in flight that is neither replaced nor idle, so it answers 409 forever"
    fix: "In card 7, say what `watchServer` does when `check` answers exit on a replaced binary and `CheckBinary` returns without exec: return `exitReplaced`, so the server exits and the next `lym view open` starts one."
  - id: F18
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/plan/07-hubview-action-runner.md:121
    summary: "selfexec's Replaced logs at Info on every call that sees the change, and card 7 calls it at every wake while a closing server waits for its actions, so the poll repeats an Info line, against selfexec's rule that nothing a poll repeats logs above Debug"
    fix: "In card 7, have `watchServer` stop calling `Replaced` once `check` has marked the server closing on a replaced binary, keeping the result it had (`internal/selfexec/selfexec.go:104-110`)."
  - id: F19
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/plan/08-hubview-header-and-switches.md:67
    summary: "Card 7 declares the why as hubview's unexported viewWhy, and card 8's autonomySetter in viewcli writes the same text as its own literal, so the one value D10 asks every write to carry lives in two places that can drift"
    fix: "In card 7, create the constant as the exported `hubview.ViewWhy`, and in card 8 have `autonomySetter` pass `hubview.ViewWhy`."
  - id: F20
    severity: LOW
    class: consistency
    origin: lens:repo-invariants
    location: _lym/plan/04-dobbyengine-gate-host-overrides.md:8
    summary: "internal/dobbyengine/doc.go says beam.gate_host is read only through a closed list of lookups; GateHostOverrides is another reader, so the sentence must be rewritten, but card 4 lists doc.go under Extends, which only adds"
    fix: "Move `internal/dobbyengine/doc.go` from card 4's `**Extends:**` to `**Edit:**`, and name `GateHostOverrides` as the reader of one place's own value in the sentence at `internal/dobbyengine/doc.go:422-424`. Checked with `lym loom validate-plan --overlay`: no new blocking finding."
  - id: F21
    severity: LOW
    class: consistency
    origin: lens:repo-invariants
    location: _lym/plan/06-anchor-waits-for-view-actions.md:13
    summary: "internal/fabriccli/doc.go describes what an anchor move waits on and ends; card 6 adds the wait for live view-action records but keeps doc.go under Uses"
    fix: "Move `internal/fabriccli/doc.go` from card 6's `**Uses:**` to `**Extends:**`, and add one sentence after `A move ends the dobbies it must` (`internal/fabriccli/doc.go:136`) saying the move first waits while an owner it ends holds a live `view-action` record. Checked with `lym loom validate-plan --overlay`: no new blocking finding."
  - id: F22
    severity: LOW
    class: design
    origin: lens:guard-reach
    location: _lym/plan/04-dobbyengine-gate-host-overrides.md:22
    summary: "GateHostOverrides skips a place marked Absent or with an empty Name, but its one caller, card 9, hands only the head places of local beams and board tasks, so neither branch can be reached"
    fix: "In card 4, drop the skip of an `Absent` place and of a place with an empty `Name`, and say that the caller hands the head places of local beams and board tasks only."
  - id: F23
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/plan/11-hubview-dev-mode.md:78
    summary: "Card 11 refuses an action POST in dev mode with 403, but the frame's htmx-config swaps only 409 and 422, so a click on a dev-mode page shows nothing, while the spec says a refused action shows its refusal under the item"
    fix: "In card 11, add a `{\"code\":\"403\",\"swap\":true,\"error\":false}` entry ahead of the `[45]..` entry in `templates/frame.html`'s htmx-config, which card 11 already edits, so the dev-mode refusal shows under the item."
---

### [BLOCKING] A1 offers none of the spec's circling or goto actions

**Location:** `_lym/plan/07-hubview-action-runner.md:76`

**Issue:** D11 makes the inbox follow the spec's A1, and the spec says the A1 buttons are `circling continue` and `circling accept` for a review escalation, `resume` for the rest, and `goto` with a row picker. Card 7 offers `resume`, `cancel` and `decision` on every A1 item. `ClassReviewEscalation` reaches the operator at the third halt (`stopclass/stopclass.go:150`). `lym loom resume` refuses a run awaiting a circling decision and names the circling verbs. The view therefore offers no working settling action for that halt. D9's `a row of the run's recipe` argument has no row that uses it.

### [BLOCKING] A second action on a running item starts a second child

**Location:** `_lym/plan/07-hubview-action-runner.md:107`

**Issue:** The disabled forms are rendered state only. `checkAction` has no running-flight check, and a new action replaces the item's flight. A stale form, a double click or a hand-posted form starts a second child. The first child is then unreachable through `/end`, which is keyed by item, and it holds the re-exec and idle exit until `runproc` ends it. The same gap exists for `serveAutonomy`.

### [BLOCKING] Kept outcomes have no way back into the re-exec'd server

**Location:** `_lym/plan/07-hubview-action-runner.md:111`

**Issue:** Card 7 writes ended outcomes to `State.Outcomes` and keeps them in `startingState` under `KeepIdentity`. Flights live in the server's memory, and `ServerConfig` gains only the `OutcomesChanged` writer, with nothing that hands the kept outcomes to `NewServer`. Card 8's test wants the child's refusal under the switch after the re-exec (D1's criterion), and no step of the plan produces it.

### [BLOCKING] Dev-mode port rule breaks the kept port on re-exec

**Location:** `_lym/plan/11-hubview-dev-mode.md:84`

**Issue:** Card 11 says a dev-mode Run listens on a free port other than `State.Port` and records it in `DevPorts`. Read literally, a dev-mode re-exec picks a new port, against D1. The card also never says where `lym view open` and the launcher find a running dev server's port: `handHub`, `WriteLauncher` and `runningState` read `State.Port` (`viewcli/open.go`, `hubview/state.go`).

### [BLOCKING] Tests write bytes into another module's config file

**Location:** `_lym/plan/00-overview.md:39`

**Issue:** The overview's shared test decision, applied in card 8 (line 86) and card 9 (line 82), makes the child refuse by writing bytes that do not parse as YAML over `shuttle.yaml` and `gate.yaml`. PATTERN-test-stand-ins: a test edits no byte of another module's config file, and provokes an error by removing the file or making it unreadable. `snapshotFile` reads the file under the lock and refuses on a read error, so an unreadable file gives the same refusal.

### [BLOCKING] Card 9's test hand-writes gatecli's farm machine record

**Location:** `_lym/plan/09-hubview-farm-panel.md:79`

**Issue:** The farm machine record under `farm-machines/<name>/machine.json` is gatecli's record, written by `lym gate farm pair`. A viewcli test that writes it by hand is a stand-in for another module's record. gatecli's pair test (`pair_integration_linux_test.go:559-567`) shows that the real verb leaves the record against an SSH port where nothing answers.

### [BLOCKING] Card 9 breaks TestValidateLayouts

**Location:** `_lym/plan/09-hubview-farm-panel.md:16`

**Issue:** `validateLayout` lists the sorted panel names in its unknown-panel refusal (`hubview/layout.go:62-65`). The `UnknownPanel` row asserts the substring `one of: gate-runs, hubs, inbox` (`hubview/layout_test.go:50`), which no longer appears once `farm` is registered. Card 9 does not list the test, so its own tier0 gate fails.

### [BLOCKING] Card 7's stop path hangs TestRun's cleanup

**Location:** `_lym/plan/07-hubview-action-runner.md:123`

**Issue:** `startRun` cancels `ctx` and then waits on `<-done` with no deadline (`hubview/run_test.go:115-118`). Its `After` is a fake clock that fires only when a test calls `wake`. With card 7's stop path, which checks only at a base-interval wake, `Run` never returns in the cleanup of any subtest that leaves the server running.

### [MEDIUM] sessionEnvNames has no search behind it and misses variables

**Location:** `_lym/plan/07-hubview-action-runner.md:101`

**Issue:** D9 drops every lym session variable. The card's list has no search behind it. A search of the `LYM_*` names finds these the list lacks:
- a tented session's `LYM_WORKTREE`, `LYM_GIT_SHIM_DIR` and `LYM_CODE_STORE` (`shuttleengine/tentaccount.go:218-225`);
- `TENTER_CONFIG_DIR`;
- the gate's `LYM_GATE_TEST_PID`;
- the per-shell `LYM_GATE_CHILD_` markers.

Each of these reaches a child of a server started from such a session.

### [MEDIUM] A3's form takes one finding with no severity

**Location:** `_lym/plan/07-hubview-action-runner.md:97`

**Issue:** The spec's A3 opens a form for one or more findings, each a change with a severity. Card 7 offers one finding with no severity, although the verb's findings file takes `severity` per item.

### [MEDIUM] A dev-mode serve drops the dev paths it took

**Location:** `_lym/plan/11-hubview-dev-mode.md:80`

**Issue:** `startingState` drops every `Dev` path whatever the mode (`hubview/run.go:200-203`). Card 11 keeps that, so a dev-mode re-exec loses the hubs it took through `/hubs`. D15 drops them only for a serve without `--dev`.

### [MEDIUM] Card 9 names no flight key for its switches

**Location:** `_lym/plan/09-hubview-farm-panel.md:69`

**Issue:** Card 7 keys flights by inbox kind, slug and ask, and card 8 names a header key for the tenting switch. Card 9's farm, placement and per-machine throttle switches need keys of their own for their flights and `/end`, and the card names none.

### [MEDIUM] The tier1 tests' config children leave detached pushers behind

**Location:** `_lym/plan/09-hubview-farm-panel.md:79`

**Issue:** The `lym config` children of cards 8 and 9 write a hubforge hub's config. The autonomy test card 3 moves sets `FABRIC_SKIP_PUSH=1` and `BOARD_SKIP_GIT=1` because the same writes otherwise start detached pushers that outlive the test (`beamcli/autonomytoggle_integration_test.go:30-32`). The planned server environment names neither.

### [LOW] The answer check admits asks the verb never answers

**Location:** `_lym/plan/07-hubview-action-runner.md:92`

**Issue:** `parent-review answer` answers only the run's latest ask, and the inbox lists every open ask. The check passes an older one, which the verb always refuses. Card 7's test relies on this.

### [LOW] Card 10's owner-refusal claim covers fewer actions than it says

**Location:** `_lym/plan/10-hubview-runs-owned-elsewhere.md:39`

**Issue:** For a run owned elsewhere, the asks and pull request are not read, so their items never exist. A post of `answer` or `pr-continue` meets the no-item refusal before the owner check.

### [LOW] Local facts still read for a run owned elsewhere

**Location:** `_lym/plan/10-hubview-runs-owned-elsewhere.md:34`

**Issue:** D3 asks for pushed records only. `readRuns` still reads the prime's local notice episode file for the run (`viewcli/runs.go:93-95`). `ChildLanding` and the park mark come from the local child before card 10 replaces it.

### [LOW] A closing server whose binary reverts never exits

**Location:** `_lym/plan/07-hubview-action-runner.md:121`

**Issue:** `CheckWith` execs nothing once `changedTwice` sees no change (`selfexec/selfexec.go:84-86`). Card 7 then has no exit for a closing server, which goes on answering 409.

### [LOW] Replaced logs at Info on every wake while closing

**Location:** `_lym/plan/07-hubview-action-runner.md:121`

**Issue:** `Replaced` logs `selfexec: the binary changed on disk` at Info on each call that sees the change. The closing wait calls it every wake.

### [LOW] The why text lives in two places

**Location:** `_lym/plan/08-hubview-header-and-switches.md:67`

**Issue:** `viewWhy` is unexported in hubview, and viewcli's `autonomySetter` repeats the literal `the hub view`.

### [LOW] dobbyengine's doc keeps a closed list of gate_host readers

**Location:** `_lym/plan/04-dobbyengine-gate-host-overrides.md:8`

**Issue:** `dobbyengine/doc.go:422-424` lists the only readers of the per-task keys. Card 4 adds one and only extends the doc.

### [LOW] fabriccli's doc omits the move's new wait

**Location:** `_lym/plan/06-anchor-waits-for-view-actions.md:13`

**Issue:** The package doc describes the move's waits and ends (`fabriccli/doc.go:128-142`). Card 6 keeps it under Uses.

### [LOW] GateHostOverrides guards states its caller never hands in

**Location:** `_lym/plan/04-dobbyengine-gate-host-overrides.md:22`

**Issue:** Card 9 hands only the head places of local beams and board tasks. None is `Absent` or has an empty `Name`.

### [LOW] Dev mode's 403 is never shown

**Location:** `_lym/plan/11-hubview-dev-mode.md:78`

**Issue:** The frame's `responseHandling` swaps 409 and 422 and treats every other 4xx as an error without a swap (`hubview/templates/frame.html:5`). A dev-mode click therefore shows nothing.

## Rejected

- affected-set finding 3, that `pattern/PATTERN-cli-cobra.md:83` goes stale as viewcli calls more packages: the entry was already stale before this plan. viewcli calls `burlerengine`, `dobbyengine`, `landingshed`, `loomshed`, `pairteardown`, `runfsm`, `shedengine`, `shedrun`, `shuttleengine` and `stopclass` today (`internal/viewcli/runs.go:13-31`), none of them listed. It describes a deviation, sets no rule a card breaks, and no card's change makes it newly false in kind.
- I considered and did not raise card 10's use of the fetched tip's committer time as the push age. The card states that choice and its reason, and D3 asks for the age of the last push, which the tip's commit time stands in for.
