# Card 7 — the hub view runs its actions as the operator's children, and the inbox offers them

**Create:**
- `plan:internal/hubview#actionChildWaitBound` -> `const actionChildWaitBound = 10 * time.Second`
- `plan:internal/hubview#viewWhy` -> `const viewWhy = "the hub view"`
- `plan:internal/hubview#sessionEnvNames` -> `var sessionEnvNames = []string{}`
- `plan:internal/hubview#actionSpec` -> `type actionSpec struct`
- `plan:internal/hubview#actionTable` -> `func actionTable() map[string]actionSpec`
- `plan:internal/hubview#actionRequest` -> `type actionRequest struct`
- `plan:internal/hubview#checkAction` -> `func checkAction(name string, hub Hub, form url.Values) (actionRequest, error)`
- `plan:internal/hubview#childEnv` -> `func childEnv(environ []string) []string`
- `plan:internal/hubview#flight` -> `type flight struct`
- `plan:internal/hubview#lifecycle` -> `type lifecycle struct`
- `plan:internal/hubview#lifecycle.begin` -> `func (l *lifecycle) begin(note func() string) (end func(), err error)`
- `plan:internal/hubview#ActionOutcome` -> `type ActionOutcome struct`
- `plan:internal/hubview#stateRecord.setOutcomes` -> `func (r *stateRecord) setOutcomes(outcomes []ActionOutcome) error`
- `plan:internal/hubview#lifecycle.check` -> `func (l *lifecycle) check(replaced, idle, stopped bool) (closing, exit bool)`
- `plan:internal/hubview#lifecycle.notes` -> `func (l *lifecycle) notes() []string`
- `plan:internal/hubview#Server.runAction` -> `func (s *Server) runAction(hub Hub, request actionRequest) (*flight, error)`
- `plan:internal/hubview#Server.serveAction` -> `func (s *Server) serveAction(w http.ResponseWriter, r *http.Request)`
- `plan:internal/hubview#Server.serveEnd` -> `func (s *Server) serveEnd(w http.ResponseWriter, r *http.Request)`
- `plan:internal/hubview#TestLifecycle` -> `func TestLifecycle(t *testing.T)`
- `plan:internal/viewcli#worktreesOf` -> `func worktreesOf(prime *lymcwd.Location) func(slug string) (string, bool)`
- `plan:internal/viewcli#startBuiltServer` -> `func startBuiltServer(t *testing.T, bin, stateHome string, env []string, args ...string) hubview.State`
- `plan:internal/viewcli#postAction` -> `func postAction(t *testing.T, st hubview.State, target string, form url.Values) (int, string)`
- `plan:internal/viewcli#TestViewActions_CheckTheirArgumentsAndKeepTheVerbsRefusal` -> `func TestViewActions_CheckTheirArgumentsAndKeepTheVerbsRefusal(t *testing.T)`

**Edit:**
- `internal/hubview#Hub`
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
- `internal/hubview/doc.go`
- `internal/viewcli#readHub`
- `internal/viewcli#listHubs`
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

**After:**
- `1-runproc-view-action-role`

**Intent:**
D9's child runner, D1's hold of the re-exec, the idle exit and the stop while an action is in flight, and D11's inbox actions (A1's settling actions, A3's answer form, A5's `pr-continue`).

The action table (`actionTable`, one `actionSpec` per action name, a fixed map):

| Action | Verb run | Runs in | Owner |
|---|---|---|---|
| `resume` | `loom resume --why <why>` | the run's task worktree | the run's slug |
| `cancel` | `batten cancel <slug> --why <why>` | the hub's prime | the run's slug |
| `decision` | `loom decision add --by operator --title <t> --decision <d> --rationale <r>` | the run's task worktree | the run's slug |
| `answer` | `loom parent-review answer --ask <n>` with `--satisfied`, or `--findings-file <file>` | the run's task worktree | the run's slug |
| `pr-continue` | `loom pr-continue` | the run's task worktree | the run's slug |

`<why>` is `viewWhy`.
Each run verb runs in the run's task worktree, as D9 says, and names no slug there.
`batten cancel` alone runs in the prime, since it takes the slug only from the prime or a beam (`internal/battencli/cancelcmd.go:57`).
An `actionSpec` names the inbox kind the action serves, the verb's fixed words, where it runs and the arguments `checkAction` takes from the form.
Cards 8 and 9 add the tenting, throttle, farm and placement rows to the same table.

`checkAction(name, hub, form)` checks every argument against the hub's records before any child starts, and answers each refusal as an error the route turns into 422 under the item, each naming its way forward:
- an action name the table lacks: `no action <name>; the actions are <names>`;
- a `slug` with no item of the action's kind in `InboxItems(hub.runs())` now, such as a slug the hub's board lacks or a run that is no longer halted:
  `no <kind> item of the run <slug> waits now; refresh the page for the items that do`;
- for `answer`, an `ask` that is no number of one of that run's open asks: `the run <slug> has no open ask <n>; refresh the page for its open asks`;
- for every run verb but `cancel`, a run whose task worktree `hub.WorktreeOf` does not find on this machine:
  `the task worktree of <slug> is not on this machine; act on it from the machine that holds it, which lym fabric pairs lists`;
- a free-text field (`title`, `decision`, `rationale`, a finding) that is empty: `fill in <field>`.
Free text goes to the verb as one argument, never through a shell.
An `answer` with findings has its text written as a one-finding YAML list (`findings: [{change: <text>}]`) to an owner-only file made through `lymtemp.CreateTemp`, removed once the child ends.

The child runner (`Server.runAction`):
- It starts the verb with `exec.Command` on the binary `ServerConfig.LymBinary` names (`selfexec.LymBinary` in production), in the worktree of the table row, with `childEnv(os.Environ())`.
  `childEnv` drops every variable `sessionEnvNames` lists: `agentname.StrandNameEnv`, `agentname.ParentEnv`, `agentname.LymBinEnv`, `logger.TraceIDEnv`, `pauserecord.RunProcessEnv`, `tenting.InsideEnv`, `gateslot.InheritEnv`, `gateslot.PrebuiltLymEnv` and `ReexecEnv`.
  Each verb then sees the operator's own unnamed shell, which `parent-review answer`, `decision add --by operator`, `pr-continue` and the settling verbs admit.
- It starts the child in its own session and group through `proc.Detach`, logs the spawn through `internal/logger`, and registers it with `runproc.Register(fabriclayout.RunProcDir(hub.Path), owner, runproc.ChildRecord(pid, runproc.RoleViewAction, argv))`, so the run's `EndSubject` or the hub's teardown ends it.
- One goroutine of the server waits on each child with `cmd.Wait`, so no child outlives its waiter; on the end it reads the refusal from the verb's envelope (`{"ok":false,"error":…}` on its output), keeps it on the item's `flight`, removes the record with `runproc.Remove`, removes a findings file, and ends the action's `lifecycle` entry.
- The request waits on the child at most `Options.ActionWait`, which is `actionChildWaitBound` when zero.
  A child that ended answers 200 with the item's line, or 422 with the verb's refusal under the item; past the bound it answers 200 with the item shown as still running, while the child runs on and its goroutine keeps waiting, so the bound cuts no verb's write.
- An item's `flight` (action, owner, pid, start, done, refusal) stays on the server, keyed by the item's kind, slug and ask, until another action on that item replaces it.
  `PanelRequest` gains `Flights func(key string) (flight, bool)`, which `servePanel` fills, so a panel's next refresh shows a running child, or the outcome it kept, refusal included.
  A nil `Flights`, as a hand-built `PanelRequest` in a test has, reports no flight.
- An ended flight's outcome is also written to the state record: `State` gains `Outcomes []ActionOutcome` (item key, action, end time, refusal), written through `stateRecord.setOutcomes` from a new `ServerConfig.OutcomesChanged` seam that `Run` fills.
  `startingState` keeps the previous record's outcomes when `KeepIdentity` holds, so a refusal kept on an item still shows once the server re-exec'd, and a fresh server starts with none.
- While an item's child runs, its actions are disabled and it offers the end action, `POST /h/<shortname>/end` with the item's key: `serveEnd` calls `runproc.EndRecord(dir, owner, pid, os.Getpid())` for that one child and starts no child.
  An end posted for an item with no running child, as a page not yet refreshed posts after its child ended, answers 422 `the action already ended; its outcome shows at the next refresh` and signals nothing.

D1's hold (`lifecycle`, one lock of the server):
- `begin(note)` registers an action in flight under the lock and returns its end; `note` describes it when asked, so a note can name a pid known only once the action's child started.
  While the server is closing `begin` refuses with 409:
  `the hub view server is closing, to restart onto its new binary or to stop, once these actions end: <notes>; end each with the end action on its item, or end the process the note names; then take this action again once the page refreshes`.
  The end action never calls `begin`, so the server takes it while closing.
- `check(replaced, idle, stopped)` runs under the same lock: a replaced binary or a stop marks the server closing; it answers exit only when no action is in flight and the server is closing or idle, and an idle exit marks the server closing first, so no action starts between the check and the exit.
- `Options` gains `Replaced func() bool`, which viewcli fills from the same `selfexec` watcher as `CheckBinary`; a nil `Replaced` reads as not replaced.
  `watchServer` calls `Replaced` and `check` at each wake, calls `CheckBinary` (which execs) only once `check` answers exit on a replaced binary, and returns `exitIdle` only once it answers exit on an idle one.
  Once `ctx` ends, as on SIGTERM or SIGINT, `watchServer` calls `check` with `stopped` at each wake of the base interval and returns `exitStopped` only once it answers exit, so a stop, like a re-exec, waits for every action in flight and no child outlives the goroutine that waits on it.
  The wake intervals and the request stamp stay as they are otherwise.
  Nothing holds the lock while it waits on an action, and the image a re-exec starts calls `proc.ReapInheritedChildren` before it starts any child, as `runServe` does now.
- `notes()` lists each action in flight, `<action> of <owner> (pid <pid>)`, which the closing 409, card 8's autonomy note and card 11's waiting note name.

The inbox (`inboxPanel.Render`, `templates/inbox.html`):
- An A1 item (`KindOperatorHalt`) offers `resume`, `cancel` and a `decision` form with title, decision and rationale; an A3 item (`KindAsk`) offers the answer form, satisfied or one finding; an A5 item (`KindPullRequest`) offers `pr-continue`.
  A2, A4 and A6 items offer none.
  `InboxItem` gains `Ask int`, the ask's number, which `InboxItems` sets on an A3 item.
- Each form posts with `hx-post` to `/h/<shortname>/a/<action>` with hidden `slug` (and `ask`) fields and swaps its answer into the item's status line; no inline script or style is added, so the frame's CSP holds.
- An item with a running child shows `running <action> since <age>`, its forms disabled, and the end button; an item whose child ended with a refusal shows the refusal under it.
  `view.css` styles the status line.

`Hub` gains `Prime string`, the anchor path of the hub's prime, and `WorktreeOf func(slug string) (string, bool)`, the anchor path of a run's task worktree on this machine; `NewServer` routes `POST /h/{shortname}/a/{action}` and `POST /h/{shortname}/end`.
viewcli's `readHub` and `listHubs` fill both from the prime (`prime.AnchorPath()`, `worktreesOf(prime)` through `pairOf`), so hubview still imports no `lymcwd` directly.
`serveCommand` gains the hidden `--action-wait` duration flag (zero is `actionChildWaitBound`), which `serveOptions` passes as `Options.ActionWait` with `Replaced` and `LymBinary: selfexec.LymBinary`.

Bound: the view runs only the verbs in its table, with the arguments `checkAction` lets through, and each verb keeps every refusal it has.
A process holding the token runs each of them as the operator's unnamed shell (D2's bound); the dropped `agentname.StrandNameEnv` is what the shell guard refuses a run's agent to set or read.

Docs: `docs/hub-view.md` drops "The items carry no actions yet", describes the actions, the 422 under the item, the still-running state with its end action, the closing 409 and the hold of the re-exec, the idle exit and the stop, and states the trust bound above.
Its URL table gains `POST /h/<shortname>/a/<action>` and `POST /h/<shortname>/end`, and its `state.json` row names the kept action outcomes.
`pattern/PATTERN-daemon-wakeups.md`'s hub view bullet adds that the wake's re-exec, idle and stop checks wait while an action is in flight.
`doc.go` of `internal/hubview` describes the action table, the child runner and the hold.

Tests:
- `runOptions` sets `Replaced` to a func answering false; `TestRun`'s subtest `FailedReexecEndsTheServerAndAKeptIdentityServesAgain` sets it to answer true, so its `CheckBinary` still runs at the first wake, and its first subtest wants a kept identity's state to carry the previous record's `Outcomes` while a fresh one carries none.
- `TestLifecycle` (tier0, package `hubview`) drives `lifecycle` alone:
  `check(true, false, false)` with one action in flight answers closing and no exit, and a `begin` then refuses with the 409 naming the action's note; once the action's end ran, `check` answers exit;
  `check(false, true, false)` with an action in flight answers no exit, and with none answers exit and refuses a later `begin`;
  `check(false, false, true)` with an action in flight answers closing and no exit, and once its end ran answers exit.
  It adds well under 0.1 seconds to one tier0 run.
- `TestInboxPanel` (tier0) gains a subtest: the full tile holds a `resume`, `cancel` and `decision` form for alpha's halt, an answer form for delta's ask 1, a `pr-continue` form for delta's pull request, and no form in the held halts' group; with a `Flights` that reports alpha's `cancel` running, alpha's forms are disabled and its end button shows; with one that reports a refusal, the refusal shows under alpha.
  It adds well under 0.1 seconds to one tier0 run.
- `seedHaltedRun` takes the halt's class, so one hub can hold a halt the operator settles and one the orch settles; `TestListHubs` passes `stopclass.ClassOperatorStep`, as it seeded before.
- `TestViewActions_CheckTheirArgumentsAndKeepTheVerbsRefusal` (tier1, package `viewcli`, in a Linux-only file with the helpers `startBuiltServer` and `postAction`) runs the built `lym view serve` with a state home of its own, hands it a hubforge hub, and seeds through `seedHaltedRun` a run halted at an operator step and one halted at a row defect, at autonomy `halts`.
  It records two open parent asks of the first run through `burlerengine.RecordParentAsk` and `MarkParentAskPosted`, both before their deadlines.
  - The inbox shows the first run in A1 with its settling forms and the second in A2 with none (D11).
  - An `answer` for the slug `no-such-run` answers 422 whose body is `checkAction`'s own text, `no asks item of the run no-such-run waits now; refresh the page for the items that do`, which no verb words;
    an `answer` of the first run with `ask=9` answers 422 with `the run <slug> has no open ask 9; refresh the page for its open asks`;
    the state record's `Outcomes` then holds no entry for either, since only an ended child keeps one (D9: refused before any child runs).
  - An `answer` of ask 1, satisfied, reaches the verb, which answers only the run's latest ask; the server answers 422 with the verb's refusal under the item, and the next panel request still lists ask 1 with that refusal under it (D9: the verb's refusal under the item while the item stays).

**ImpactSummary:** New action runner, routes and inbox forms in hubview, a lifecycle lock threaded through the watch loop's re-exec, idle and stop paths, two Hub fields and a serve flag filled by viewcli; the existing panels and routes keep their behaviour while no action runs.

**Commit:** 7: hub view: run the inbox's actions as the operator's children
