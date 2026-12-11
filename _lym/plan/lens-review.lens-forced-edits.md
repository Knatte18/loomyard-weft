```yaml
lens: forced-edits
outcome: reported
```

Task: forced-edits lens review of the 11-card plan.

Every existing glyph the cards list resolved through `lym quarry resolve`, so none of the findings below is about a misspelled glyph.

1. **MEDIUM — Card 2, completion-signal tripwire.** Card 2 adds negative-verdict exits in a file the tripwire does not scan, and adds brokered branches to functions it does scan; no card lists the tripwire's audited sets.
   - The new exits are the join's failures: "ended with no result", "absent from the listing" and `ErrJoinCapPassed`, plus `resultOfBrokered` mapping a recorded failure. They go in the new `internal/shuttleengine/brokered.go`.
   - The scanned branches are in `Run.Wait` (wait.go), `Run.Stop` and `Runner.StopStrand` (stop.go) and `Runner.attach` (attach.go).
   - `internal/shuttleengine/completionsignal_enforcement_test.go:35` limits `completionSignalScannedFiles` to wait.go, attach.go, stop.go, apierrorretry.go and accountrelaunch.go. Its header says a file that grows a verdict belongs in that list.
   - `auditedNegativeVerdictReturns` is keyed by function and marker, with `Errorf` as a marker. Any new `fmt.Errorf` return on the brokered `Stop`, `StopStrand` or `attach` path changes the counts and fails `TestCompletionSignal_NegativeVerdictReturnSites`.
   - Card 2 lists neither `internal/shuttleengine#completionSignalScannedFiles` nor `internal/shuttleengine#auditedNegativeVerdictReturns`.
   - Fix: add both under Edit, with the join's exits audited and their justification.

2. **MEDIUM — Card 2, PATTERN fit.** The join's rule contradicts `PATTERN-shuttle-provider-seam`, and the card records no departure.
   - Card 2's join takes a run as finished only on its recorded result, "whatever its output files show", and its test row asserts a failed verdict over present files.
   - `PATTERN-shuttle-provider-seam` (PATTERN.md, "Agents and prompts") requires "a negative finish after `allOutputFilesExist`". The tripwire's message at completionsignal_enforcement_test.go:257 names that entry.
   - D5 licenses the rule, but the plan records no `Pattern-Departure` and no Shared Decision citing the entry's text.
   - Fix: add a Shared Decision citing the entry, plus a commit trailer on card 2.

3. **LOW — Card 4, stale header comment.** Card 4 adds `tenting` to `internal/shuttleengines#allowedImports`, but the file's header comment would still list the old set.
   - `internal/shuttleengines/seam_enforcement_test.go:2` says production code "imports only the engine packages it registers, reed's name seam and the agent-name parser".
   - That sentence goes wrong once `tenting` is allowed, and no card lists it. It is a comment in the test file the card already edits through the `allowedImports` member.

4. **LOW — Card 2, stale file doc comment.** Card 2 moves `Runner.Inject` and `Runner.AcceptStartupGate` out of run.go, but run.go's file doc comment still says it holds the Run handle's public surface.
   - The comment at `internal/shuttleengine/run.go:1-5` names Start, Wait, Interrupt and Send.
   - `shuttleengine/doc.go` is listed, but the moved members' new files need their own file doc comments.
   - The moves don't make the comment wrong today, so this is only a note.

5. **LOW — Card 6, set coverage.** Card 6 covers the two battencli sites the decision record names, but battencli still builds reed and the runner inline elsewhere, with no in-tent route or refusal:
   - `internal/battencli#IntakeShuttle` (dobbywire.go:50-65), reached from `boardcli/intakestart.go:151`;
   - `childDriverAlive` (wire.go:118);
   - `ArbiterStrandLive` (dobbynotice.go:217);
   - wire.go:1008, :1319, :1375-1385 and :1661, all inside `battenCLI.wire`.
   - The scope list caps battencli at the two sites, so this is a note. A tented `lym board intake start` would still reach a socket. The plan never says these sites are host-only.

6. **LOW — Card 5, empty owner.** Card 5 hands `gatefixer.Registrar` an empty owner inside a tent, and the card's account of that matches the code; there is no forced edit here.
   - `internal/gatefixer/registrar.go:18-21` returns nil for an empty owner.
   - The fixer's `Deps.Register` is then nil on that path, and `gatefixer/spawn.go` treats a nil `Register` as "no registration".

No finding from these checks:
- **Test environment:** tmuxkit.Main unsets the tent mark (`tmuxkit.go:620`), so an existing test can't inherit it from a tented gate run.
- **Import cycles:** creelcli's dependencies include shuttleengines and areacli but none of the caller packages that import `creelcli.BrokerDial`, and tenting does not depend on shuttleengines.
- **Daemon-wakeups scan:** the join and the retry are capped waits, so they do not need to join `unboundedWaitFiles`.

Tool calls made:
1. `lym quarry resolve` on the plan's existing glyphs; my context had no confirmation they resolve.
2. The same resolve filtered for unresolved glyphs, plus the unknown-verb text tests and gatecli's rig `reed` field; the first output was too verbose to read.
3. The `gatefixer.Registrar` body, the daemon-wakeups file list, the shedarbiter and sheddriver seam allowlists, and `go list -deps` cycle checks; my context had none of these.
4. The tent mark in testkit and the gate, gatefixer's `Deps.Reed` type, the daemon-wakeups mechanism and the completion-signal scan; I needed to know whether tests inherit the mark and which files are tripwired.
5. tmuxkit's handling of the tent mark and the completion-signal audited set; my context lacked the scanned-file list and the marker rules.
6. The moved shell-nudge members' markers and the strandrig test; I needed to confirm whether the moves change the tripwire's counts.
