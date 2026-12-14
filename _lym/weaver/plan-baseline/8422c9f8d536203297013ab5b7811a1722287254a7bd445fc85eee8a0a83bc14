# Card 7 — the hub view runs its actions as the operator's children, and the inbox offers them

**Create:**
- `plan:internal/hubview#actionChildWaitBound` -> `const actionChildWaitBound = 10 * time.Second`
- `plan:internal/hubview#ViewWhy` -> `const ViewWhy = "the hub view"`
- `plan:internal/hubview#sessionEnvNames` -> `var sessionEnvNames = []string{}`
- `plan:internal/hubview#findingSeverities` -> `var findingSeverities = []string{}`
- `plan:internal/hubview#actionSpec` -> `type actionSpec struct`
- `plan:internal/hubview#actionTable` -> `func actionTable() map[string]actionSpec`
- `plan:internal/hubview#actionRequest` -> `type actionRequest struct`
- `plan:internal/hubview#itemKey` -> `func itemKey(kind InboxKind, slug string, ask int) string`
- `plan:internal/hubview#checkAction` -> `func checkAction(name string, hub Hub, form url.Values) (actionRequest, error)`
- `plan:internal/hubview#childEnv` -> `func childEnv(environ []string) []string`
- `plan:internal/hubview#flight` -> `type flight struct`
- `plan:internal/hubview#lifecycle` -> `type lifecycle struct`
- `plan:internal/hubview#lifecycle.begin` -> `func (l *lifecycle) begin(key string, note func() string) (end func(), err error)`
- `plan:internal/hubview#ActionOutcome` -> `type ActionOutcome struct`
- `plan:internal/hubview#stateRecord.setOutcomes` -> `func (r *stateRecord) setOutcomes(outcomes []ActionOutcome) error`
- `plan:internal/hubview#lifecycle.check` -> `func (l *lifecycle) check(replaced, idle, stopped bool) (closing, exit bool)`
- `plan:internal/hubview#lifecycle.notes` -> `func (l *lifecycle) notes() []string`
- `plan:internal/hubview#Server.runAction` -> `func (s *Server) runAction(hub Hub, request actionRequest) (*flight, error)`
- `plan:internal/hubview#Server.serveAction` -> `func (s *Server) serveAction(w http.ResponseWriter, r *http.Request)`
- `plan:internal/hubview#Server.serveEnd` -> `func (s *Server) serveEnd(w http.ResponseWriter, r *http.Request)`
- `plan:internal/hubview#TestLifecycle` -> `func TestLifecycle(t *testing.T)`
- `plan:internal/gaterun#ChildMarkerPrefix` -> `const ChildMarkerPrefix = "LYM_GATE_CHILD_"`
- `plan:internal/gateslot#FarmRunEnvNames` -> `func FarmRunEnvNames() []string`
- `plan:internal/viewcli#worktreesOf` -> `func worktreesOf(prime *lymcwd.Location) func(slug string) (string, bool)`
- `plan:internal/viewcli#readRows` -> `func readRows(pair *lymcwd.Location, slug string) []string`
- `plan:internal/viewcli#circlingActions` -> `func circlingActions(class stopclass.Class, child shedengine.Status) []string`
- `plan:internal/viewcli#TestCirclingActions` -> `func TestCirclingActions(t *testing.T)`
- `plan:internal/viewcli#startBuiltServer` -> `func startBuiltServer(t *testing.T, bin, stateHome string, env []string, args ...string) hubview.State`
- `plan:internal/viewcli#postAction` -> `func postAction(t *testing.T, st hubview.State, target string, form url.Values) (int, string)`
- `plan:internal/viewcli#TestViewActions_CheckTheirArgumentsAndKeepTheVerbsRefusal` -> `func TestViewActions_CheckTheirArgumentsAndKeepTheVerbsRefusal(t *testing.T)`

**Delete:**
- `internal/gaterun#childMarkerPrefix`

**Edit:**
- `internal/gaterun#newChildMarker`
- `internal/hubview#Hub`
- `internal/hubview#HubRun`
- `internal/hubview#Halt`
- `internal/hubview#ParentAsk`
- `internal/hubview#ServerConfig`
- `internal/hubview#Server`
- `internal/hubview#NewServer`
- `internal/hubview#Options`
- `internal/hubview#Run`
- `internal/hubview#watchServer`
- `internal/hubview#State`
- `internal/hubview#startingState`
- `internal/hubview#PanelRequest`
- `internal/hubview#Server.servePanel`
- `internal/hubview#InboxItem`
- `internal/hubview#InboxItems`
- `internal/hubview#inboxLine`
- `internal/hubview#inboxPanel.Render`
- `internal/hubview#TestInboxPanel`
- `internal/hubview_test#runOptions`
- `internal/hubview_test#TestRun`
- `internal/hubview/templates/inbox.html`
- `internal/hubview/static/view.css`
- `internal/hubview/static/view.js`
- `internal/hubview/doc.go`
- `internal/viewcli#readHub`
- `internal/viewcli#listHubs`
- `internal/viewcli#readRuns`
- `internal/viewcli#readHalt`
- `internal/viewcli#readAsks`
- `internal/viewcli#serveCommand`
- `internal/viewcli#serveOptions`
- `internal/viewcli#seedHaltedRun` -> `func seedHaltedRun(t *testing.T, h *hubforge.Hub, slug string, class stopclass.Class) string`
- `internal/viewcli#TestListHubs`
- `docs/hub-view.md`
- `pattern/PATTERN-daemon-wakeups.md`

**Uses:**
- `plan:internal/runproc#RoleViewAction`
- `plan:internal/runproc#Remove`
- `internal/runproc#ChildRecord`
- `internal/runproc#Register`
- `internal/runproc#EndRecord`
- `internal/loomrecipe#RowNames`
- `internal/loomrecipe#BouncerRunSubdir`
- `internal/shedrun#ReadSeed`
- `internal/burlerengine#ReadParentReport`
- `internal/gaterun/doc.go`
- `internal/gateslot/doc.go`

**After:**
- `1-runproc-view-action-role`

**Intent:**
D9's child runner, D1's hold of the re-exec, the idle exit and the stop while an action is in flight, and D11's inbox actions (A1's settling actions, A3's answer form, A5's `pr-continue`).

The action table (`actionTable`, one `actionSpec` per action name, a fixed map):

| Action | Verb run | Runs in | Owner |
|---|---|---|---|
| `resume` | `loom resume --why <why>` | the run's task worktree | the run's slug |
| `circling-continue` | `loom circling continue --why <why>` | the run's task worktree | the run's slug |
| `circling-accept` | `loom circling accept --why <why>` | the run's task worktree | the run's slug |
| `goto` | `loom goto --to <row> --why <why>` | the run's task worktree | the run's slug |
| `cancel` | `batten cancel <slug> --why <why>` | the hub's prime | the run's slug |
| `decision` | `loom decision add --by operator --title <t> --decision <d> --rationale <r>` | the run's task worktree | the run's slug |
| `answer` | `loom parent-review answer --ask <n>` with `--satisfied`, or `--findings-file <file>` | the run's task worktree | the run's slug |
| `pr-continue` | `loom pr-continue` | the run's task worktree | the run's slug |

`<why>` is `ViewWhy`.
Each run verb runs in the run's task worktree, as D9 says, and names no slug there.
`batten cancel` alone runs in the prime, since it takes the slug only from the prime or a beam (`internal/battencli/cancelcmd.go:57`).
An `actionSpec` names the inbox kind the action serves, the verb's fixed words, where it runs and the arguments `checkAction` takes from the form.
Cards 8 and 9 add the tenting, throttle, farm and placement rows to the same table.

`checkAction(name, hub, form)` checks every argument against the hub's records before any child starts, and answers each refusal as an error the route turns into 422 under the item, each naming its way forward:
- an action name the table lacks: `no action <name>; the actions are <names>`;
- a `slug` with no item of the action's kind in `InboxItems(hub.runs())` now, such as a slug the hub's board lacks or a run that is no longer halted:
  `no <kind> item of the run <slug> waits now; refresh the page for the items that do`;
- for `answer`, an `ask` that is not the number of the run's latest ask while that ask is open, which alone the verb answers:
  `the run <slug> has no open ask <n> that takes an answer, which only its latest ask does; refresh the page for it`;
- for `goto`, a `to` that is not one of the item's `Rows`, the rows of the run's recipe (D9):
  `the recipe of <slug> has no row <to>; pick a row from the list`;
- for every run verb but `cancel`, a run whose task worktree `hub.WorktreeOf` does not find on this machine:
  `the task worktree of <slug> is not on this machine; act on it from the machine that holds it, which lym fabric pairs lists`;
- a free-text field (`title`, `decision`, `rationale`, a finding's `change`) that is empty: `fill in <field>`;
- a finding's `severity` outside `findingSeverities` (BLOCKING, MEDIUM, LOW, NIT): `pick a severity: <severities>`.
Free text goes to the verb as one argument, never through a shell.
An `answer` with findings posts one `change` and one `severity` field per finding, in order.
Its findings are written through a YAML encoder, as the `findings` list of `change` and `severity` items the verb's `--findings-file` reads, to an owner-only file made through `lymtemp.CreateTemp`, removed once the child ends.

The child runner (`Server.runAction`):
- It takes `lifecycle.begin` before it starts anything, with the hub's shortname and the item's key joined as `<shortname>/<key>`, so no second child starts while one of the same hub's item runs.
- It starts the verb with `exec.Command` on the binary `ServerConfig.LymBinary` names (`selfexec.LymBinary` in production), in the worktree of the table row, with `childEnv(os.Environ())`.
  `childEnv` drops every variable `sessionEnvNames` lists, every variable `gateslot.FarmRunEnvNames()` names and every variable whose name starts with `gaterun.ChildMarkerPrefix`, which this card exports in place of the unexported constant.
  `sessionEnvNames` holds `agentname.StrandNameEnv`, `agentname.ParentEnv`, `agentname.LymBinEnv`, `logger.TraceIDEnv`, `pauserecord.RunProcessEnv`, `tenting.InsideEnv`, `tenting.WorktreeEnv`, `tenting.GitShimDirEnv`, `tenting.CodeStoreEnv`, `tenting.ConfigDirEnv`, `gateslot.InheritEnv`, `gateslot.PrebuiltLymEnv`, `gaterun.EnclosingGateEnv` and `ReexecEnv`.
  `gateslot.FarmRunEnvNames` returns `farmwire.RunEnv`, `farmwire.JUnitFileEnv` and `farmwire.ResultsConfigEnv`, so hubview imports no `internal/farmwire` (PATTERN-gate-farm).
  The search behind both sets of names is `grep -rhoE '"(LYM|TENTER)_[A-Z0-9_]+' internal cmd --include=*.go`, keeping the names a session, a tented session or a gate run, a farm's included, sets on its processes; names only tests set stay.
  Each verb then sees the operator's own unnamed shell, which `parent-review answer`, `decision add --by operator`, `pr-continue` and the settling verbs admit.
- It starts the child in its own session and group through `proc.Detach`, logs the spawn through `internal/logger`, and registers it with `runproc.Register(fabriclayout.RunProcDir(hub.Path), owner, runproc.ChildRecord(pid, runproc.RoleViewAction, argv))`, so the run's `EndSubject` or the hub's teardown ends it.
- One goroutine of the server waits on each child with `cmd.Wait`, so no child outlives its waiter.
  On the end it reads the refusal from the verb's envelope (`{"ok":false,"error":…}` on its output), keeps it on the item's `flight`, writes the outcome to the state record, removes the record with `runproc.Remove` and removes a findings file.
  It ends the action's `lifecycle` entry last, so a re-exec the end lets through never runs ahead of the outcome's write.
- The request waits on the child at most `Options.ActionWait`, which is `actionChildWaitBound` when zero.
  A child that ended answers 200 with the item's line, or 422 with the verb's refusal under the item; past the bound it answers 200 with the item shown as still running, while the child runs on and its goroutine keeps waiting, so the bound cuts no verb's write.
- An item's `flight` (action, owner, pid, start, done, refusal) stays on the server, keyed by the hub's shortname and the item's key, until another action on that item replaces it, which happens only once it ended.
  `itemKey(kind, slug, ask)` is `<kind>/<slug>/<ask>`, `ask` being 0 for any item but an ask; a switch of cards 8 and 9 has a fixed key with no `/`, so no switch key equals an item key.
  `PanelRequest` gains `Flights func(key string) (flight, bool)`, over the page's hub, which `servePanel` fills, so a panel's next refresh shows a running child, or the outcome it kept, refusal included.
  A nil `Flights`, as a hand-built `PanelRequest` in a test has, reports no flight.
- An ended flight's outcome is also written to the state record: `State` gains `Outcomes []ActionOutcome` (hub shortname, item key, action, end time, refusal), written through `stateRecord.setOutcomes` from a new `ServerConfig.OutcomesChanged` seam that `Run` fills.
  `startingState` keeps the previous record's outcomes when `KeepIdentity` holds, and a fresh server starts with none.
  `ServerConfig` gains `Outcomes []ActionOutcome`, which `Run` fills from the starting state, and `NewServer` seeds one ended flight from each, so a refusal kept on an item still shows once the server re-exec'd.
- While an item's child runs, its actions are disabled and it offers the end action, `POST /h/<shortname>/end` with the item's key: `serveEnd` calls `runproc.EndRecord(dir, owner, pid, os.Getpid())` for that one child and starts no child.
  An end posted for an item with no running child, as a page not yet refreshed posts after its child ended, answers 422 `the action already ended; its outcome shows at the next refresh` and signals nothing.

D1's hold (`lifecycle`, one lock of the server):
- `begin(key, note)` registers an action in flight under the lock and returns its end; `note` describes it when asked, so a note can name a pid known only once the action's child started.
  While the server is closing `begin` refuses with 409:
  `the hub view server is closing, to restart onto its new binary or to stop, once these actions end: <notes>; end each with the end action on its item, or end the process the note names; then take this action again once the page refreshes`.
  The key holds the hub's shortname, so a running action of one hub refuses nothing of another.
  While an action of the same key is in flight it refuses with 422, checked under the same lock, so a stale page, a double click or a hand-posted form starts no second child:
  `<note> still runs here; end it with the end action, or end the process the note names, or wait for its outcome at the next refresh`.
  The end action never calls `begin`, so the server takes it while closing.
- `check(replaced, idle, stopped)` runs under the same lock: a replaced binary or a stop marks the server closing; it answers exit only when no action is in flight and the server is closing or idle, and an idle exit marks the server closing first, so no action starts between the check and the exit.
- `Options` gains `Replaced func() bool`, which viewcli fills from the same `selfexec` watcher as `CheckBinary`; a nil `Replaced` reads as not replaced.
  `watchServer` calls `Replaced` and `check` at each wake, and stops calling `Replaced` once it answered true, keeping that answer, since each true answer logs at Info.
  It calls `CheckBinary` (which execs) only once `check` answers exit on a replaced binary.
  A failed exec ends the loop with `exitReplaced`, as now.
  A `CheckBinary` that returns without trying an exec is called once more at the next wake: a binary deployed again since `Replaced` last answered is then seen twice and exec'd.
  A second such return, as when the binary is the starting one again, ends the loop with `exitReplaced`, so a closing server never stays and the next `lym view open` starts one.
  It returns `exitIdle` only once `check` answers exit on an idle server.
- Once `ctx` ends, as on SIGTERM or SIGINT, `watchServer` calls `check` with `stopped` at once, and waits for the base interval and calls it again only while it answers no exit, which is while an action is in flight.
  It returns `exitStopped` only once it answers exit, so a stop, like a re-exec, waits for every action in flight and no child outlives the goroutine that waits on it.
  The wake intervals and the request stamp stay as they are otherwise.
  Nothing holds the lock while it waits on an action, and the image a re-exec starts calls `proc.ReapInheritedChildren` before it starts any child, as `runServe` does now.
- `notes()` lists each action in flight, `<action> of <owner> (pid <pid>)`, which the closing 409, the busy 422, card 8's autonomy note and card 11's waiting note name.

The inbox (`inboxPanel.Render`, `templates/inbox.html`):
- An A1 item (`KindOperatorHalt`) offers `resume`, `goto` with a row picker over its `Rows`, `cancel` and a `decision` form with title, decision and rationale.
  An A1 item also offers each circling action its `Circling` names, `circling-continue` and `circling-accept` for a review escalation, as `docs/design/gui/spec.md` A1 says.
  It keeps `resume`, which the circling verbs leave to be run once they recorded the decision; at an awaiting review row the verb refuses before that and names them.
  An item with no `Rows` offers no `goto`.
- An A3 item (`KindAsk`) whose ask is the run's latest offers the answer form; an older open ask offers none.
  The form answers satisfied, or holds one or more findings, each a `change` text and a `severity` picked from `findingSeverities`.
  It renders one finding row and an add button, and a delegated click handler in `static/view.js` adds a row by cloning the last.
- An A5 item (`KindPullRequest`) offers `pr-continue`.
  A2, A4 and A6 items offer none.
- `InboxItem` gains `Ask int` and `Latest bool`, which `InboxItems` sets on an A3 item, and `Circling []string` and `Rows []string`, which it sets on a halt item.
  They come from `ParentAsk.Latest`, `Halt.Circling` and `HubRun.Rows`, new fields that viewcli fills.
- Each form posts with `hx-post` to `/h/<shortname>/a/<action>` with hidden `slug` (and `ask`) fields and swaps its answer into the item's status line; no inline script or style is added, so the frame's CSP holds.
- An item with a running child shows `running <action> since <age>`, its forms disabled, and the end button; an item whose child ended with a refusal shows the refusal under it.
  `view.css` styles the status line.

viewcli's run read fills the new fields:
- `readAsks` sets `Latest` on the ask that is the record's `Latest()`.
- `readHalt` sets `Halt.Circling` to `circlingActions(class, child)`, the circling actions open for the halt:
  - both, for the class `stopclass.ClassReviewEscalation` or `stopclass.ClassBudgetEscalation`;
  - both, for the class `stopclass.ClassOperatorStep` on a child awaiting at a row `loomrecipe.BouncerRunSubdir` reads as a Bouncer row, which is a review escalation that awaits the operator alone;
  - `circling-accept` alone, for a child blocked at `loomshed.NameFinalize`, where accept settles fix reviews that ran out of rounds and continue is refused;
  - none otherwise.
- `readRuns` sets `HubRun.Rows` for a halted run whose task worktree stands here to `readRows(pair, slug)`: `loomrecipe.RowNames` of the recipe of the child's seed, `shedrun.RecipeTapestry` when it has none; a failed read leaves it empty with a warning.

`Hub` gains `Prime string`, the anchor path of the hub's prime, and `WorktreeOf func(slug string) (string, bool)`, the anchor path of a run's task worktree on this machine; `NewServer` routes `POST /h/{shortname}/a/{action}` and `POST /h/{shortname}/end`.
viewcli's `readHub` and `listHubs` fill both from the prime (`prime.AnchorPath()`, `worktreesOf(prime)` through `pairOf`), so hubview still imports no `lymcwd` directly.
`serveCommand` gains the hidden `--action-wait` duration flag (zero is `actionChildWaitBound`), which `serveOptions` passes as `Options.ActionWait` with `Replaced` and `LymBinary: selfexec.LymBinary`.

Bound: the view runs only the verbs in its table, with the arguments `checkAction` lets through, and each verb keeps every refusal it has.
A process holding the token runs each of them as the operator's unnamed shell (D2's bound); the dropped `agentname.StrandNameEnv` is what the shell guard refuses a run's agent to set or read.

Docs: `docs/hub-view.md` drops "The items carry no actions yet", describes the actions, the 422 under the item, the still-running state with its end action, the closing 409 and the hold of the re-exec, the idle exit and the stop, and states the trust bound above.
It says that `goto` leaves the run paused, so its item leaves the inbox, and that `lym loom resume` in the task worktree runs it on.
Its URL table gains `POST /h/<shortname>/a/<action>` and `POST /h/<shortname>/end`, and its `state.json` row names the kept action outcomes.
`pattern/PATTERN-daemon-wakeups.md`'s hub view bullet adds that the wake's re-exec, idle and stop checks wait while an action is in flight.
`doc.go` of `internal/hubview` describes the action table, the child runner and the hold.

Tests:
- `runOptions` sets `Replaced` to a func answering false; `TestRun`'s subtest `FailedReexecEndsTheServerAndAKeptIdentityServesAgain` sets it to answer true, so its `CheckBinary` still runs at the first wake.
  Its first subtest's previous record holds an outcome, and the fresh state carries none.
  Before the kept-identity server starts, the second subtest writes one outcome with a refusal into the record, for a halted run of a hub that server's `ListHubs` returns.
  It then wants the record to keep the outcome and an inbox panel request to show the refusal (D1).
- `TestRun` gains a subtest: a stop with nothing in flight returns without a clock wake.
- `TestLifecycle` (tier0, package `hubview`) drives `lifecycle` alone:
  a second `begin` of one key refuses with the 422 while the first is in flight, and passes once it ended;
  `check(true, false, false)` with one action in flight answers closing and no exit, and a `begin` then refuses with the 409 naming the action's note; once the action's end ran, `check` answers exit;
  `check(false, true, false)` with an action in flight answers no exit, and with none answers exit and refuses a later `begin`;
  `check(false, false, true)` with an action in flight answers closing and no exit, and once its end ran answers exit.
  It adds well under 0.1 seconds to one tier0 run.
- `TestInboxPanel` (tier0) gains a subtest.
  The full tile holds `resume`, `goto`, `cancel` and `decision` forms for alpha's halt and no circling form there.
  A halt whose `Circling` names both actions also holds both circling forms.
  Delta's latest ask 1 holds an answer form with a `change` field, a `severity` select of the four severities and the add button, and an older open ask holds none.
  Delta's pull request holds a `pr-continue` form, and the held halts' group no form.
  With a `Flights` that reports alpha's `cancel` running, alpha's forms are disabled and its end button shows; with one that reports a refusal, the refusal shows under alpha.
  It adds well under 0.1 seconds to one tier0 run.
- `TestCirclingActions` (tier0, package `viewcli`) is a table over the classes and child states above: both escalation classes and an operator step awaiting at `Code-Bouncer` answer both actions, a blocked `Finalize` answers accept alone, and an operator step blocked at `Code-Review` none.
  It adds well under 0.1 seconds to one tier0 run.
- `seedHaltedRun` takes the halt's class, so one hub can hold a halt the operator settles and one the orch settles; `TestListHubs` passes `stopclass.ClassOperatorStep`, as it seeded before.
- `startBuiltServer` adds `FABRIC_SKIP_PUSH=1` and `BOARD_SKIP_GIT=1` to the server's environment, which `childEnv` keeps, since they are no session variables.
  Without them each `lym config` child starts detached pushers that outlive the test.
- `TestViewActions_CheckTheirArgumentsAndKeepTheVerbsRefusal` (tier1, package `viewcli`, in a Linux-only file with the helpers `startBuiltServer` and `postAction`) runs the built `lym view serve` with a state home of its own, hands it a hubforge hub, and seeds through `seedHaltedRun` a run halted at an operator step and one halted at a row defect, at autonomy `halts`.
  It records two open parent asks of the first run through `burlerengine.RecordParentAsk` and `MarkParentAskPosted`, both before their deadlines.
  - The inbox shows the first run in A1 with its settling forms and the second in A2 with none (D11).
  - An `answer` for the slug `no-such-run` answers 422 whose body is `checkAction`'s own text, `no asks item of the run no-such-run waits now; refresh the page for the items that do`, which no verb words;
    an `answer` of the first run with `ask=9`, and one with `ask=1`, which is not the latest, each answer 422 with the no-open-ask refusal naming that number;
    the state record's `Outcomes` then holds no entry for any of them, since only an ended child keeps one (D9: refused before any child runs).
  - A `decision` for the first run, halted at Code-Review, reaches the verb, which refuses there since the task's scope is closed; the server answers 422 with the verb's refusal under the item, and the next panel request still lists the halt with that refusal under it (D9: the verb's refusal under the item while the item stays).
  - An `answer` of ask 2 with two findings, BLOCKING and NIT, answers 200, and the ask's report, read through `burlerengine.ReadParentReport`, holds both changes with their severities.

**ImpactSummary:** New action runner, routes and inbox forms in hubview, a lifecycle lock threaded through the watch loop's re-exec, idle and stop paths, two Hub fields, new run fields and a serve flag filled by viewcli, one gaterun constant exported and one new gateslot export, `FarmRunEnvNames`; the existing panels and routes keep their behaviour while no action runs.

**Commit:** 7: hub view: run the inbox's actions as the operator's children
