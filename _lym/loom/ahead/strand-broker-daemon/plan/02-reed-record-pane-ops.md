# Card 2 — Reed ends and relaunches on the pane the identity record names

**Create:**
- `plan:internal/reedengine#ServerPanes.Bindings` -> `func (p ServerPanes) Bindings() []PaneBinding`
- `plan:internal/reedengine#Engine.TakePanesFromRecords` -> `func (e *Engine) TakePanesFromRecords()`
- `plan:internal/reedengine#Engine.recordPaneLocked` -> `func (e *Engine) recordPaneLocked(s Strand, live []LivePane) string`
- `plan:internal/reedengine#Engine.ReplayStrand` -> `func (e *Engine) ReplayStrand(guid string) error`

**Edit:**
- `internal/reedengine#Engine`
- `internal/reedengine#Engine.RemoveStrand`
- `internal/reedengine#Engine.EndStrandProcess`
- `internal/reedengine#Engine.launchStrandLocked`
- `internal/reedengine#Engine.reclaimDeadNameLocked`
- `internal/reedengine#Engine.ReplaceStrand`
- `internal/reedengine#TestStrandIdentityRecords`
- `internal/reedengine/doc.go`

**Uses:**
- `internal/reedengine#ServerPanes`
- `internal/reedengine#Engine.ListServerPanes`
- `internal/reedengine#Engine.killReplacedOwnWindowPaneLocked`
- `internal/reedengine#Engine.launchRevivedLocked`
- `internal/reedengine#Engine.SetRevival`
- `internal/reedengine#StrandIdentity`
- `internal/reedengine#Engine.RelaunchStrand`

**Intent:**
D2 and D3: the broker places a caller by the pane pids reed's server reports, and hands reed the record's binding as the pane an `end` kills and the previous pane a relaunch replaces, so no kill of the mode reads reed.json's `paneId`.

`ServerPanes.Bindings` answers every live, not dead, pane of the server listing with its pane id and `#{pane_pid}`, as `PaneBinding` values; strandbroker (card 7) reads the caller's pane from it.

`Engine` gains an unexported `recordPanes bool` field, zero meaning reed.json decides as today; `TakePanesFromRecords` sets it.
Strandbroker's end and the host runner's relaunches (cards 7 and 8) build the target worktree's engine and call it before any op, so the shuttle runner over that engine, its stop and its relaunch included, take panes from the records too.
`recordPaneLocked` answers a strand's own pane in that mode: the binding of its own identity record (this engine's anchor and server), when live holds that pane with the bound pid, else empty.
A reed.json `PaneID` that differs from that answer is logged at Warn and refuses nothing, so a task that edits reed.json cannot block its orch's `end`.
`recordPaneLocked`, the record-pane branches' pane list and `ReplayStrand` live in `internal/reedengine/identity.go`, and `strand.go` has little room under its length cap, so each edit there is a call of at most a few lines.

- `RemoveStrand`: in that mode the pane ids handed to `killStrandPanes` are each removed strand's `recordPaneLocked` answer, read against one `listSessionPanes` listing, never `removeStrandLocked`'s reed.json ids.
- `EndStrandProcess`: in that mode the pane it kills is `recordPaneLocked`'s answer, never `st.Strands[idx].PaneID`.
  shuttle's account relaunch ends the strand's process through it (`stopForRelaunch`, `internal/shuttleengine/stop.go:147`), so a `paneId` a tent writes into a held strand's reed.json gets no pane killed.
- `launchStrandLocked`: in that mode `previousPaneID` is `recordPaneLocked`'s answer, empty for the held or unbound strand a relaunch targets, so `killReplacedOwnWindowPaneLocked` never kills a pane reed.json alone names.
  Every launch path goes through it, so `RelaunchStrand`, `ReplayStrand`, a revival and the account relaunch in shuttle all follow the mode.
- `reclaimDeadNameLocked` and `ReplaceStrand`: in that mode each hands `killStrandPanes` the removed strands' `recordPaneLocked` answers, read against one `listSessionPanes` listing, as `RemoveStrand` does, never `removeStrandLocked`'s reed.json ids.
  The runner's ungated start reaches the reclaim through the add.
  Unverified: whether any broker path reaches `ReplaceStrand`; the edit makes the mode hold on every kill site either way.

`ReplayStrand` is the `replay` relaunch of one strand: under the op lock it refuses an unknown strand and one whose record binds a live pane with the matching pid,
then launches the strand, held or holding no live record binding on this engine's server, through `launchRevivedLocked`, which takes its stored `ResumeCmd`, else `Cmd`, through the revival rewrite `SetRevival` set, clears the held mark and saves, as `RelaunchStrand` does.
It runs in record-pane mode, so the replaced pane is empty.
It relaunches that strand alone, never the worktree's other unbound strands as `Resume` would, and `Resume` leaves a held strand down (`planResumeLaunches`).
The refusal of a strand whose pane is live names the way forward: ending the strand through the broker's `end`, then starting it again.

What this lets through: nothing reed did not do before; it narrows every kill of the mode to the pane a record outside every tent binds, and `ReplayStrand` relaunches one held or unbound strand with its own stored line under the revival rewrite.
Bound: a record's binding counts only on its own server, and a pane whose pid no longer matches is killed by no path of this mode.

`TestStrandIdentityRecords` (tier0, fake tmux through `installFakeTmux`, about 0.3 s more) gains a subtest:
- a strand added and bound to pane `%2` whose reed.json `PaneID` is rewritten to `%9`, with the fake answering `answerWindowPanes` listing both `%2` and `%9` in the session's own windows, and `list-panes` through `encodeLivePanes` with `%2`'s bound pid,
  is removed by `RemoveStrand` on an engine set by `TakePanesFromRecords`, and the fake's `kill-pane` argv names `%2` and never `%9`;
  the same rewrite without the mode kills `%9`, which holds the mode's effect against the default;
- the same setup ended by `EndStrandProcess` in the mode kills `%2` and never `%9`;
- `recordPaneLocked` of a held strand whose binding is cleared and whose reed.json names `%9` answers empty;
- `ListServerPanes` over a fake `list-panes -a` answer of a live pane and a dead one, through `Bindings`, answers the live pane's id and pid alone.
The `Bindings` row guards placement, which grants a caller its scope, so it is a row of its own.

`doc.go` gains the record-pane mode and `ReplayStrand`.

**ImpactSummary:** Engine gains one field and one setter; RemoveStrand, EndStrandProcess, launchStrandLocked, reclaimDeadNameLocked and ReplaceStrand branch on it, defaulting to today's behaviour for every existing caller; ServerPanes gains one read-only method; ReplayStrand is a new op whose only caller is the host runner (card 8).
