# Card 10 — Reed's and orch's list, status, remove and stop go through the broker in a tent; their other verbs refuse

**Create:**
- `plan:internal/reedcli#reedCLI.wireTented` -> `func (c *reedCLI) wireTented(location *lymcwd.Location) error`
- `plan:internal/reedcli#brokeredStrandOps` -> `type brokeredStrandOps struct`
- `plan:internal/reedcli#brokeredStrandOps.Status` -> `func (o brokeredStrandOps) Status() (reedengine.StatusResult, error)`
- `plan:internal/reedcli#brokeredStrandOps.ResolveStrandGUID` -> `func (o brokeredStrandOps) ResolveStrandGUID(name string) (string, error)`
- `plan:internal/reedcli#brokeredStrandOps.RemoveStrand` -> `func (o brokeredStrandOps) RemoveStrand(guid string, recursive bool) (reedengine.Removed, error)`
- `plan:internal/reedcli#brokeredStrandOps.MarkRetiring` -> `func (o brokeredStrandOps) MarkRetiring(guid string, retiring bool) error`
- `plan:internal/reedcli#brokeredStrandOps.Down` -> `func (o brokeredStrandOps) Down() (reedengine.DownResult, error)`
- `plan:internal/orchcli#wireTented` -> `func wireTented(c *orchCLI, location *lymcwd.Location) error`
- `plan:internal/orchcli#brokeredOrchStrands` -> `type brokeredOrchStrands struct`
- `plan:internal/orchcli#brokeredOrchStrands.Strands` -> `func (o brokeredOrchStrands) Strands() ([]reedengine.StrandStatus, error)`
- `plan:internal/orchcli#brokeredOrchStrands.RemoveStrand` -> `func (o brokeredOrchStrands) RemoveStrand(guid string) error`
- `plan:internal/orchcli#brokeredOrchStrands.AddStrand` -> `func (o brokeredOrchStrands) AddStrand(spec reedengine.AddSpec) (reedengine.Strand, error)`
- `plan:internal/orchcli#brokeredOrchStrands.ReplaceStrand` -> `func (o brokeredOrchStrands) ReplaceStrand(guid string, spec reedengine.AddSpec) (reedengine.Strand, error)`
- `plan:internal/orchcli#tentedRestartHint` -> `const tentedRestartHint = "the watcher is dead and a tented status cannot restart it; run lym beam start from a host shell"`

**Edit:**
- `internal/reedcli#reedCLI`
- `internal/reedcli#Command`
- `internal/reedcli#reedCLI.listCmd`
- `internal/reedcli#reedCLI.removeCmd`
- `internal/areacli#attachClientCmd`
- `internal/areacli#placeWindowCmd`
- `internal/orchcli#commandOf`
- `internal/orchcli#orchCLI.statusCmd`

**Extends:**
- `internal/reedcli/doc.go`
- `internal/areacli/doc.go`
- `internal/orchcli/doc.go`

**Uses:**
- `plan:internal/shuttleengine#NoBrokerRequest`
- `plan:internal/shuttleengines#Access`
- `plan:internal/shuttleengines#AccessSpec`
- `plan:internal/shuttleengines#Reed`
- `plan:internal/creelcli#BrokerDial`
- `internal/shuttleengine#Runner.StopStrand`
- `internal/reedcli#strandOps`
- `internal/reedcli#reedCLI.strandEngine`
- `internal/reedcli#reedCLI.statusCmd`
- `internal/orchcli#wireCLI`
- `internal/orchcli#strandOps`
- `internal/orchcli#errStartLockHeld`
- `internal/orchcli#startLockHeldHint`
- `internal/orchcli#orchCLI.stopOrch`
- `internal/orchcli#orchCLI.restartWatcher`
- `internal/orchroute#ReadingOf`

**After:**
- `2-shuttle-brokered-runner`
- `3-strandbroker-client`
- `4-reed-access-seam`

**Intent:**
D6 for reedcli, areacli and orchcli, as the added-after-Discussion entry "Tented list, status and remove go through the broker" rules:
inside a tent (`tenting.Inside`) `lym reed list`, `status` and `remove`, and `lym orch status` and `stop`, take their reed access from `shuttleengines.Access` with `creelcli.BrokerDial(location)` as the dial.
They answer from the brokered `Reed`'s list and end a strand through the brokered runner's `StopStrand`, which sends the broker's `end` (card 2).
Only a verb whose reed work no broker request covers refuses, through `shuttleengine.NoBrokerRequest` naming the verb, so each such refusal names the host shell as the way forward.
The orch stencil, row notices, creel's way forward and help texts send tented agents to the routed verbs, so they keep working there.

reedcli:
- `Command`'s persistent pre-run, inside a tent, refuses before its early return for the window verbs every verb that builds a reed engine or reaches a tmux server with no broker request behind it:
  the verbs that attach a client, arrange windows or follow clients (`attach`, `window`, `follow`, `place-window`, `arm-window`, `retile`, `switch`, `detach`), and `up`, `down`, `add`, `resume`, `watchdog` and `button`.
  The reaching input is any of those verbs run from a tented pane.
  The socket-probe verb (`tenting.SocketProbeVerb`), which the tent check runs inside a tent to test that no socket is reachable, stays unrefused.
  For `list`, `status` and `remove` it resolves the location as today and calls `wireTented` in place of `wireLocation`, so no in-process reed engine is built.
  The file header comment of `internal/reedcli/cli.go`, which names the verbs the pre-run skips, gains the in-tent refusal and the tented wiring.
- `wireTented` builds an `AccessSpec` from the reed and shuttle configs, the reed geometry, the location's config `Dirs` and `hubgeom.EngineWorktree`, and the dial, calls `Access`, and keeps the access's runner and `Reed` on two new `reedCLI` fields, with the hub path and anchor as `wireLocation` sets them.
  `strandEngine` is unchanged: `wireTented` sets the existing `strands` seam to a `brokeredStrandOps` over the runner and `Reed`, so `statusCmd` and `removeCmd` read it with no branch of their own.
  The doc comment of the `strands` and `spawnRemove` fields, which calls them test seams, is rewritten: `strands` is also the tented adapter `wireTented` sets, and nil still means the in-process engine.
- `brokeredStrandOps.Status` answers the `Reed`'s `Status`, the broker's listing of the caller's scope (D4), with an empty session and socket; `ResolveStrandGUID` answers the `Reed`'s.
  `RemoveStrand` finds the strand by GUID in that listing, calls the runner's `StopStrand`, and answers it as the one removed strand.
  The listing holds only the caller's scope, so a GUID it lacks, another slug's strand or one already gone, never reaches the broker:
  `RemoveStrand` refuses it naming the GUID as outside the caller's scope or gone, with the way forward `lym reed status`, which lists the strands in scope, and the host shell for a strand outside it.
  The reaching input is `lym reed remove <guid>` from a tented pane for a GUID its listing lacks.
  `MarkRetiring` and `Down` return `NoBrokerRequest` naming their op, a fail-loud wiring guard: `down` is refused in the pre-run and `removeCmd` refuses `--detach` first.
- `removeCmd`, on a tented `reedCLI`, refuses `--detach` and `--recursive` after the argument check, since the broker's `end` takes one strand and cascades nothing:
  - `--recursive` names the way forward of one `lym reed remove <guid>` per strand the caller started, which the tent can run, or the host shell.
  - `--detach` is a strand removing itself, which is no strand it started and lies outside D4's scope.
    Its refusal names the way forward: the strand's starter or its orch ends it with a tented `lym reed remove <guid>`, which D4 admits for both, or a host shell does.
  The reaching inputs are `lym reed remove --name <n> --detach` and `lym reed remove <guid> --recursive` from a tented pane.
  Two lines lym composes run `--detach` inside a tented session, and the refusal is their outcome there:
  `lym shuttle open`'s exit line (`internal/shuttleengine/open.go:115`) leaves the open session's strand with its pane, which its starter or orch removes as the refusal names;
  the LLM driver's teardown (`internal/loomcli/driverprompt.go:160`) leaves a dead driver strand, which the next `lym loom start`'s `loom-driver` host runner removes, as D5 has it remove a dead driver strand.
  Neither line changes, since no broker request lets a strand end itself.
- `listCmd`, on a tented `reedCLI`, answers its rows from the `Reed`'s `Status` instead of walking every worktree through `fabricengine.List` and `worktreeDirectory`:
  name, GUID and liveness per listed strand, with `worktree`, `pane_id` and `title` empty and `drift` false, since the listing carries no pane and the tent reads no other worktree's reed.
  The listing is the caller's scope, so a task's tented list shows its own slug's strands and an orch's its worktree and the runs it parents.

areacli:
- `attach-client` and `place-window` refuse inside a tent at the start of their RunE; the reaching input is either verb from a tented pane.

orchcli:
- `commandOf`'s persistent pre-run, inside a tent, refuses before it calls `wireCLI` the verbs no broker request covers: `watch`, which holds the watcher's pane sends, `move-account`, which relaunches through reed's server, and `remote-control-on`, which reads panes through `creelcli.HubStrands` and marks one.
  The reaching input is any of them from a tented pane.
  For every other verb it calls `wireCLI` as today and then, inside a tent, `wireTented`.
- `wireTented` loads the reed config and the reed geometry again, since `wireCLI` keeps both only as locals (`internal/orchcli/cli.go:264-273`), builds an `AccessSpec` from them, `c.shuttleCfg`, the location's config `Dirs`, `hubgeom.EngineWorktree` and the dial, calls `Access`, and sets `c.runner` to the brokered runner and `c.strands` to a `brokeredOrchStrands` over it and the `Reed`.
  `brokeredOrchStrands.Strands` answers the listing's strands, each listed strand that is not live carrying `reedengine.DownPaneDead`, since the broker's liveness is its pane's, so `orchroute.ReadingOf` gives `status` a `strand_down` as it does from reed.
  `RemoveStrand` calls the runner's `StopStrand`, so `stop` ends the orch strand through the broker's `end`, which D4 lets an orch caller take for a strand of its own worktree.
  `AddStrand` and `ReplaceStrand` return `NoBrokerRequest`, a fail-loud wiring guard: only the bring-up calls them, through `BeamUp`, which no orch verb runs.
  `wireTented` keeps `c.recordStop` as `wireCLI` set it: `RecordInterruptedStop` reads and writes the run record under the worktree's `.lym` and reaches no reed, so `stop` still records the run as interrupted before the end.
  It sets `c.spawnWatcher` to return `NoBrokerRequest` naming the watcher's restart, since a watcher started in the tent would run `lym orch watch`, which the pre-run refuses there.
- `statusCmd` treats a restart error matching `shuttleengine.ErrNoBrokerRequest` as it treats `errStartLockHeld`: it restarts nothing and still writes its envelope, with `watcher_restarted` false and the hint `tentedRestartHint`, which names `lym beam start` from a host shell.
  So a tented orch keeps its status reading while its watcher is dead, and the one way forward it reads is a step a host shell can take.
  The reaching input is a tented `lym orch status` while the recorded strand is listed live and no watcher holds the watch lock.
  Outside a tent `spawnWatcher` never returns that error, so the branch is skipped.
- `refresh`, `distill`, `withdraw`, `rules` and `resume-context` reach no reed server and run as today, since the orch's own session runs some of them from its hooks inside its tent.

What it lets through: a tented `list` and `status` read the broker's listing, and a tented `remove` and `orch stop` end one strand through the broker's `end`; all within the broker's placement and D4's scope, which it rules on.
Bound: the tent mark, which a process can clear, chooses only the path; a process that clears it takes today's path and fails on the socket grant D7 refuses (D6's bound).
D8: outside a tent no branch runs and `wireLocation` and `wireCLI` build what they build today, so every existing reedcli, areacli and orchcli test passes unchanged.
Card 2's `TestRunner_Brokered` rows hold the brokered `Status`, `ResolveStrandGUID` and `StopStrand` these verbs forward to, and the plan's tmux-tier test drives a tented `lym reed list`, `status`, `remove` and `attach`, so this card adds no test.
Orch's tented wiring, its `DownPaneDead` mapping and its restart hint rest on review:
a tented `lym orch status` or `stop` needs a pane in the prime or a beam whose identity record carries the orch role, and the tmux-tier test's hub runs no orch session.
Neither path can land wrong code, lose data or corrupt a record: `stop` records the run as interrupted before the end, as outside a tent, and the broker's scope bounds which strand it ends.
The refusals guard nothing a socket failure would not already stop, and the decision record checks them by review.

`orchcli.BeamUp` and `BeamDown` call `wireCLI` directly and never pass through `commandOf`, so they keep the in-process reed inside a tent too; their callers lie on paths the plan's board note on unrouted reed sites names.

Each package's `doc.go` names its tented routing and its in-tent refusals.

**ImpactSummary:** reedcli's pre-run gains one tented branch and its remove and list one each, over a new strand-ops adapter in the existing seam; areacli's two verbs gain one refusal each; orchcli's pre-run gains a refusal of three verbs and a tented rewiring of runner, strands and watcher spawn, and status gains one hint branch for a refused restart; every verb outside a tent is unchanged.
