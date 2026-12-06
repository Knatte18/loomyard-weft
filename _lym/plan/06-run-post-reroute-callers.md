# Card 6 — run-post-reroute-callers

**Edit:**
- `internal/orchcli#postNotice`
- `internal/orchcli#PostAsProgram`
- `internal/orchcli#NotifyAsker` -> `func NotifyAsker(location *lymcwd.Location, run, program, line string) (posted bool, err error)`
- `internal/orchcli#NotifyFrom` -> `func NotifyFrom(from *lymcwd.Location, run, program, line string) (posted bool, err error)`
- `internal/orchcli#TestNotifyHalt_CarriesTheRunsAutonomy`
- `internal/burlercli#burlerCLI.wireHub`
- `internal/loomcli#loomCLI.wire`
- `internal/webstercli#websterCLI.wireHub`
- `internal/reedcli#engineOOMBoundaries`
- `internal/adoptcli#hubCheckDeps`
- `internal/adoptcli#hubHoldCheckDeps`
- `internal/creelcli#parentReceiver` -> `func parentReceiver(ctx context.Context) (orchroute.Receiver, error)`
- `internal/creelcli#postCmd`
- `internal/creelcli#TestCreelCLI`

**Uses:**
- `plan:internal/orchroute#RunPostReceiver`
- `plan:internal/orchroute#Receiver`
- `plan:internal/autonomyengine#WriteTick`
- `internal/orchcli/doc.go`
- `internal/creelcli/doc.go`
- `internal/burlercli/doc.go`
- `internal/loomcli/doc.go`
- `internal/webstercli/doc.go`
- `internal/reedcli/doc.go`
- `internal/adoptcli/doc.go`
- `internal/orchcli_test#TestRunnerNotifiers_ResolveWithTheAskerRule`

**Intent:** Apply card 5's rule on every orch notice path for a run and on `lym creel post --parent`, and tag every such notice with its run (D3).

`orchcli.postNotice` resolves the orch as today, then, when `tags.Run` is set, applies `orchroute.RunPostReceiver(location, tags.Run, orch, time.Now())`.
It posts to the receiver the rule answers, with `tags.Fallback` set to the rule's fallback, through `notifyPrime` as today.
So `NotifyParent`, `NotifyParentHalt`, `NotifyRunFrom`, `NotifyRunFromHalt` and the two notices below reach the module when the rule holds.
`PostAsProgram` applies the rule the same way to its receiver when `tags.Run` is set, which covers the Drift judge's and the parent seat's asks.
`notify.go`'s file comment, which says the Notify functions differ only in the orch they reach, gains that a notice about a run reaches its dobby's autonomy module while the rule holds.

`NotifyAsker` and `NotifyFrom` set no run tag today (`internal/orchcli/notify.go`); each gains a `run` parameter, posted as `PostTags{Run: run}`, empty for a notice about no run.
Their callers pass the run (a search `grep -rn "orchcli.NotifyAsker(\|orchcli.NotifyFrom(" --include=*.go internal cmd` lists them all):
- the shuttle runner notifiers of `burlerCLI.wireHub`, `loomCLI.wire` and `websterCLI.wireHub`, and `reedcli`'s `engineOOMBoundaries`, pass the location's `WorktreeName`;
  the rule ignores a beam's or the prime's own name, so a notifier in a beam or the prime stays with the orch;
- `adoptcli`'s `hubCheckDeps` and `hubHoldCheckDeps` pass the check's subject slug, empty for `boardengine.RootSubject`.
`hubHoldCheckDeps`' `LimitNotice` posts through `orchcli.NotifyRunFrom` with `PostTags{Run: slug}` in place of `NotifyFromScoped`, signing as it does today, so a task subject's limit notice carries its run too.
`TestRunnerNotifiers_ResolveWithTheAskerRule` reads each notifier's source for `orchcli.NotifyAsker(`, which still holds.

`creelcli`'s `parentReceiver` applies the rule to the orch `orchroute.Asker` resolves, and answers the `orchroute.Receiver`.
The run is the sender's task slug, as D3 names it: the slug of the strand name `$LYM_STRAND_NAME` holds, as `agentname.Parse` reads it,
and the location's `WorktreeName` only when the caller claims no strand.
`postCmd` posts to its `Name` and sets the request's `Fallback` from it, and its output's `receiver` field names the receiver the post went to.
A `--parent` post from a pair whose parent orch records no strand is refused as today.
`internal/creelcli/cli.go` holds 980 lines against the 1000-line cap of `PATTERN-file-length`, and stays at or under it after this change;
a part of the change that would take it past the cap goes in another file of `creelcli` instead.

Tests:
`TestNotifyHalt_CarriesTheRunsAutonomy` (tier1) gains one case over its hub, where `halt-task`'s parent is the beam `halt-beam`.
Its setup holds `halt-beam`'s dobby lock on the lock path `hubgeom.DobbyGeometry(prime, "halt-beam")` gives, writes a fresh tick record with `autonomyengine.WriteTick` under `halt-beam`'s anchor,
and has the program `<shortname>:halt-beam:AUTONOMY` read its mailbox once through `creelcli.NewScopedProgramClient`, so creel takes it as a receiver.
With `halt-task` at `halts`:
- `NotifyParentHalt(task, …)` posts to `<shortname>:halt-beam:AUTONOMY` with `<shortname>:halt-beam:orch` as its fallback;
- `NotifyAsker(task, "halt-task", …)` and `NotifyFrom(beam, "halt-task", …)` post there too, by their run tag;
- at `off` each of them posts to the orch as the test checks today.
`TestCreelCLI` (tier1) gains one subtest: with the parent dobby's lock held, a fresh tick record and the module's program having read once,
`lym creel post --parent --expect-reply` from a pair at `halts` lands with `<shortname>:AUTONOMY`,
names it as `receiver`, carries the orch strand as its fallback, and the probe reports the asker awaits a reply.

**ImpactSummary:** Two re-signed notify functions with six production callers across five CLI packages, one limit notice moved onto the tagged notify, and the creel `--parent` path; every other notice keeps its receiver unless the rule holds.
