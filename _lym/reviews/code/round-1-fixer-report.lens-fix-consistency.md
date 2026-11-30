```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency lens over the fix change set, checking that its siblings and cross-references still agree.

**1. MEDIUM: `contracts/orchrole/role-autonomy.md`, Chases and Severe halts, with F4's question stall added.**
- Under `full`, the dobby now posts an unanswered agent question as `[operator] severe halt <slug> question-<id>:`. With the slack button off, `chaseStall` also sends that line to the orch.
- Severe halts says to "relay in your pane … each `[operator] severe halt` line the dobby sends you for a stall."
- Full autonomy still says "An agent's question: answer it yourself … and never relay it. The one exception is a question that shows its run cannot finish within its decision record".
- An orch under `full` with the button off gets two opposite instructions for the same line. Full autonomy's severe list ("and no other") and "only a severe halt reaches them" also say nothing about lym posting a question.

**2. LOW: `role-autonomy.md`, Chases, "A hold ends the chase."**
- F1's `liftStall` ends it only for a stall already chased. A stall not yet chased is chased `beam.halt_chase_min` after the lift.
- `dobbyengine/doc.go` and the change description say this; the role text, which now also covers question stalls, does not.

**3. LOW: `_lym/landing/summary.md`, "Role text" bullet.**
- It names only `role-autonomy.md`. The F5 change to `contracts/orchrole/orch-role.md` (three kinds of line added to the closed Notices list) is not described.

**4. LOW: `internal/dobbyengine/loop.go`, comment on `severeFailures`.**
- It says the set "guards the severe posts' reads by slug and seam". It now also guards the orch send (`slug|orch` in `sendOrch`) and the questions read, and the send is not a read.

Checked and in agreement: `template.yaml`, the `config.go` `HaltChaseMin` comment, the research note's "Built since", the `docs/overview.md` creel text, and the `creelengine/doc.go` verb description.

Tool calls (1 of 6): one grep for `halt_chase_min`/chase/stall wording across the tree, the `config.go` field comment and the `awaits-reply` mentions in `docs/overview.md` and `creelcli/doc.go`. My context had not shown which other files describe the chase or list Go-client verbs.
