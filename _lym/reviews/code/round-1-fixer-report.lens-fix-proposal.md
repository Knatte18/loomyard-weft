```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals the fixer applied as proposed (F1, F2, F3) through the fix-proposal lens.

**Finding 1: MEDIUM.** The F1 widening in `placementChecked` (`internal/creelengine/server.go`) refuses untented orch strands that have no identity record.
- **Case:** the hub's tenting switch is on, and an orch strand started before identity records were kept runs untented. It posts with a program claim such as `ly:LOOM`, which is allowed from an orch pane.
- **Trace through the changed code:**
  - `resolveSender` returns `ProgramSender`, so `Kind != KindStrand`.
  - `senderTented` takes the pane branch, and `StrandTented(orch)` is false, so `Tented` is false.
  - `placementChecked` skips only `KindStrand`, finds `HubTenting() == true`, and runs the check.
  - `checkTentedPlacement` then gets `stated = orch` and `names = []`, and refuses with "no strand identity record binds that pane".
- **Contradiction:** `summary.md`'s first design decision says the check covers tented senders only, so that strands started before records existed keep posting. The new branch breaks that for any untented strand pane that signs with a program claim.
- **Evidence:** the `placementChecked` body (the `on || err != nil` return, with no test of whether the pane's strand is tented). The `len(names) == 0` case in `identity.go` refuses.
- **Gap in the review's own premise:** the review's F1 fix says to run the check when the peer is "not judged tented" and `HubTenting` reads on. It does not separate a sender in no pane (the stripped-entry case) from one in an untented strand's pane.
- **Narrower change that holds:** apply the widened check only when `paneOfPeer` finds no pane, which is the stripped-entry case.
  - Add a `stated == ""` condition, or move the widened branch so it requires that no strand pane was found.
  - Keep the full check for tented senders.
- **Test gap:** no test row covers an untented orch pane with a program claim, a hub switch on, and no record. The new row uses pane `""`, so it cannot catch this.

**Finding 2: LOW.** The widened check also refuses a legitimate operator shell.
- **Case:** an operator's shell, or EXTERNAL sender, is in an ancestry that reaches a live pane the records still bind after reed's state dropped the strand. The check now refuses it in a tenting-on hub, where before it posted as EXTERNAL.
- **Evidence:** the `stated == ""` branch of `checkTentedPlacement`.
- **Status:** the reviewer meant this to refuse, so I record it as a consequence rather than a defect. F1's change description should state it.

F2 and F3 hold up against the cases I built. The F3 wording ("remove … and add it anew") matches `reedengine/spawn.go:153`.

No throwaway repositories created.

Further tool calls: none, because the context already held every file I needed.
