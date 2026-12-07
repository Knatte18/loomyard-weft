```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced the diff's changes to the board entry's goal points; the decision record has no `Added after Discussion` entries.

**Decisions (goal points of the board entry under `## Goal`)**
- G1: an agent asks lym to turn on Remote Control for itself.
- G2: an orch turns it on for a named strand.
- G3: lym injects creel's `remote-control` command under the name `orch.remote_control_name` forms.
- G4: the pane is then marked, as the RC button does.
- G5: a verb such as `lym orch rc-on --strand <name>` takes the strand instead of a clicking client, and is open to the strand itself and to an orch.
- G6: it works across hubs on this machine, so one orch can turn it on for another hub's orch.
- G7: it reports whether the session recorded its remote control connecting.

**Per change**
- C1, `Store.InjectCommand` widening (`internal/creelengine/verbs.go:1130-1146`, `doc.go`): traces to G1, G2 and G3. A strand may queue into its own session (G1), and a program may queue into any strand (G2 for a non-orch strand). The commit message's side effect, that an RC click on a non-orch pane is no longer refused, follows from the same widening and is forced.
- C2, `GoClient.WaitInject` (`internal/creelcli/goclient.go:204-209`): traces to G7.
- C3, `creelcli.HubPathOf` (`internal/creelcli/hubdirectory.go:57-65`): traces to G6.
- C4, `reedengine.Engine.StrandRemoteControl` / `strandRemoteControlVia` (`internal/reedengine/remotecontrol.go`): traces to G7 (the `connected` read) and to G5 (the refusals for no pane and already on).
- C5, the `--strand` mode of `rc-on`: traces to G1, G2, G5 and G6. It covers `turnOnRemoteControlForStrand`, `queueRemoteControl`, `callerStrand`, `wireOtherHub`, `remoteControlClient`, `awaitRemoteControlCommand`, and the new seams and wiring in `cli.go`.
- C6, `rc-on` unhidden and moved from `internal` to `operator` audience, with the click flags hidden and grouped (`remotecontrol.go`, the `remoteControlOnCmd` flags): traces to G5. The flag-group rules are forced by the two modes.
- C7, the `--timeout` flag and `remoteControlWaitDefault`: traces to G7.
- C8, the new lines in the orch role (`contracts/orchrole/orch-role.md:378-380`): traces to G2 and G6. Without them the orch would keep injecting a bare `/remote-control`, the failure the entry's "What was seen" describes.
- C9, doc and comment updates (`orchcli/doc.go`, `creelcli/doc.go`, `creelengine/doc.go`, `reedengine/bar.go`, file headers): forced by C1–C6.
- C10, tests (`verbs_test.go`, `orchcli/remotecontrol_test.go`, `reedengine/remotecontrol_test.go`) and the fix in commit 86bb614: forced by C1, C4 and C5.
- C11, letting a process in no strand's pane name any strand (`turnOnRemoteControlForStrand`, where `caller == ""` signs as the program; `remotecontrol.go` Long text; `orchcli/doc.go`): traces to no decision. G5 opens the verb to "the strand itself and to an orch" only. Finding F1 below.

**Per decision**
- G1: C1 and C5 (the self path, `signer = caller`, `self` returns at once).
- G2: C1, C5 and C8.
- G3: C5 (`injectRemoteControlCommand` with `remoteControlSessionName`).
- G4: no new change needed. Creel's existing delivery path (`creelcli/delivery.go` `turnOnRemoteControl`) sets the mark, and the C1 widening makes it reachable for a non-orch strand. Built.
- G5: C5, C6 and C11.
- G6: C3 and C5 (`hubOf`, `wireOtherHub`).
- G7: C2, C4, C5 and C7, but only for a caller naming another strand. Finding F2 below.

**Findings**

F1: unrequested access for a process in no strand's pane.
- Severity: MEDIUM. Class: scope.
- Location: `internal/orchcli/remotecontrol.go`, `turnOnRemoteControlForStrand` (diff piece 004, lines 179-185).
- Summary: the verb lets a process in no strand's pane of the cwd's hub name any strand and sign as the `REMOTECONTROL` program. The board entry opens the verb only "to the strand itself and to an orch". No `Added after Discussion` entry licenses this, and no `Pattern-Departure:` trailer explains it. The widening is also what lets a non-orch strand reach another hub's strands by running from that hub's directory.
- Fix: limit `--strand` callers to an orch or the strand itself. Alternatively, defer to the parent to record the operator-terminal case.
- Evidence: `_lym/discussion/decision-record.md:18`; diff 004 lines 179-185 and 351-353.

F2: a self request never reports whether the session connected.
- Severity: LOW. Class: scope.
- Location: `internal/orchcli/remotecontrol.go`, `queueRemoteControl`, the `self` branch (diff piece 004, lines 220-223).
- Summary: the goal asks that the verb "reports whether the session recorded its remote control connecting". A caller naming itself, which is G1's case, gets only `outcome: queued` and a note. The summary states this limit as the writer's own design decision, and no record entry settles it.
- Fix: have a later `rc-on --strand <self>` report `connected: true` instead of refusing with "already on". Otherwise defer to the parent to record the limit.
- Evidence: `_lym/discussion/decision-record.md:20`; diff 004 lines 220-223; `_lym/landing/summary.md` ("A self request reports no connection").

Tool calls: none. Everything came from the inherited context. I created no throwaway repositories.
