```yaml
lens: existing-paths
outcome: reported
```

Lens: existing-paths. I traced the code paths that already write or read the state D3 to D12 touch: parent routing, autonomy stamps, chases, role rendering and triage release.

**Findings**

1. **BLOCKING, D3 and Notes for the plan writer.** The reroute seam is wrong for halt notices and most run posts to the parent.
   - `orchroute.Asker` covers only `lym creel post --parent` (`parentReceiver`) and `orchcli.NotifyAsker`.
   - The driver's halt notice goes `drivewiring.go:201` → `orchcli.NotifyParentHalt` → `NotifyParent` → `parentOrchStrand` → `orchroute.FromPair`, not `Asker`.
   - These also resolve through `FromPair`, `From` or `Destination`: loom row notices (`loomcli/wiring.go:270,1010`, `cli.go:238`), the raddle verbs (`raddlewiring.go:246`, `raddleverbs.go:240`), the pre-push halt (`prepush.go:82`), the parent-seat asks (`parentseatwiring.go:93`) and the drift judge's asks (`driftwiring.go:175`).
   - So with D3 as written, halts still reach the orch directly, with an `autonomy:` stamp the level-free orch of D5 no longer reads.
   - The record's claims that "the driver's halt-notice post … resolve[s] through it" and that `Asker` is "the single resolution every parent post already goes through" are both false.

2. **BLOCKING, D3 and D5.** Lines the dobby itself posts with an `autonomy:` stamp go straight to the orch and never pass a parent reroute. The record says nothing about them.
   - Run notices: `dobbyevents.go:30-31` and `dobbydeps.go:585,601` via `NotifyRunFrom`.
   - Chase lines: `knockOffDeps.Orch`, `dobbydeps.go:1044`.
   - `[dobby triage]` lines: `dobbytriage.go:40`, `StampAutonomy`, `NotifyOrchAt`.
   - The intake line: `dobbyintake.go:49`.
   - At `halts`, a run notice or chase is the orch's to settle. Without `role-autonomy.md` the orch takes the `off` behaviour and relays it to the operator, which is a regression.
   - The module must take these lines too, or D3 must name these sites. Each `StampAutonomy` and `WithRunAutonomy` stamp also loses its only reader.

3. **MEDIUM, D4 and Open risks.** D4 leaves open how the chase clock works across the relay.
   - Creel's chase (`creelengine/chase.go`) starts once the holder reads the question. Under D3 the holder is the AUTONOMY program, which reads every tick, so the chases for the original question land in the module's own mailbox.
   - D4 does not say whether those chase lines are recognised or taken as new items.
   - D4 also does not say whether the forward to the orch is posted with expect-reply, which the orch-side chase needs.
   - `agentQuestions` (`dobbydeps.go:1111`) filters by the asker's task slug, not by the receiver. So the unanswered-question knock-off still sees the question, and that part survives.

4. **MEDIUM, D8.** `darn-from-triage` is left `orch` at `full`, so the triage path still asks the orch to release.
   - `dobbyengine/triage.go` asks `Decide(ActionDarnFromTriage)`, which stays `orch` at `full`.
   - So a triage agent's line still asks the orch to bundle and release, while D8 has the module release every draft task.
   - That gives two release paths for the same draft. D8 should change `darn-from-triage` too, or say which path wins.

5. **MEDIUM, D12.** D12's re-check of the level at settle time does not reach the existing settle code.
   - D12 says a cold agent's verdict is acted on only when its row still gives `lym` at the level read when the verdict is settled.
   - The piecer's and triage agent's settles stay in `internal/dobbyengine` (D1 keeps them there: `piecer.go`'s settle, `triageagent.go`). They do not re-check the level.
   - So D12 holds only for the answerer, unless the record names those settles as changing.

6. **LOW, D5.** `RenderRoleFile` is re-run by `Watcher.renderRoleFile` and `ResumeContext` on every resume and reload. Once the three files are removed, copies from earlier renders can linger in the orch's role directory. Nothing points at them, so they are harmless, but the "writes none of the three" criterion does not cover their removal.

**Paths traced**

- D3: `parentReceiver` → `Asker` survives. `NotifyParentHalt`, `NotifyParent`, `FromPair`, `NotifyRunFrom`, `NotifyOrchAt` and `NotifyFromScoped` all break (findings 1 and 2).
- D4: creel chase breaks (unspecified). `agentQuestions` and the knock-off survive.
- D5: the watcher's re-render and `ResumeContext` survive (finding 6). Every stamp producer loses its reader (finding 2).
- D8: `triage.go`'s `ActionDarnFromTriage` breaks (finding 4).
- D12: the piecer and triage settles break (finding 5).
- D2, D6, D7, D9, D10 and D11: no existing writer or reader conflicts beyond the above.

**Tool calls**

1. `orchcli/notify.go` functions and the `NotifyParent` callers: to see which orchroute rule halt and row notices use, which my context lacked.
2. The head of `creelengine/chase.go`, the `OpenQuestions` users and the `orchroute` walk rules: to see the chase and resolution rules.
3. `dobbydeps.go` 1030–1085: to see the knock-off and questions wiring.
4. `agentQuestions` and the `StampAutonomy` and `WithRunAutonomy` users: to find every autonomy-stamped line posted to the orch.
