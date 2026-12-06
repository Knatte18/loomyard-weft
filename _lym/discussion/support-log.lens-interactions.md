```yaml
lens: interactions
outcome: reported
```

Lens: interactions. I checked the pairs of decisions that act on the same state and found 1 BLOCKING and 5 MEDIUM findings.

**Findings**

1. **BLOCKING — D3 × D5: lines the dobby posts to the orch never pass through the module.**
   - D3 reroutes only posts that resolve through `orchroute.Asker`: an agent's `--parent`, the driver's halt notices, and the arbiter's and tackler's hand-ons.
   - The dobby posts its own lines through `orchcli` Notify* with a `DOBBY` sender. These are `[dobby notice]` run notices, chase lines, `[dobby triage]`, `[dobby piecer]`, `[dobby triage-agent]`, `[dobby report]`, `[beam drained]`, and the motif landing line that triggers Sketch promotion.
   - D5 removes `role-autonomy.md` and `role-cold-agents.md`, so the orch handles every bare item as it would at `off` and relays it to the operator.
   - Result at `halts`: a run notice is relayed instead of resumed. At `full`: a piecer's or triage agent's hand-on, a Sketch promotion and a release are relayed too.
   - D4 says the module "also mails the orch when a cold agent hands an item on", but D1 leaves those executors and their posts in `internal/dobbyengine`. Nothing routes their output to the module.
   - Fix: route every level-dependent dobby line through the module, or list each line kind and its instruction.

2. **MEDIUM — D3 / D12 × Constraint `PATTERN-autonomy-table`: the reroute compares a level in Go.**
   - D3 reroutes "when the posting run's level is not `off`", inside `orchroute.Asker`. D12's drain at `off` is the same kind of test.
   - The Constraint says the module "compares no level" and that every site asks `stopclass.Decide`. No row is named for the reroute, so `TestAutonomyLevels_ComparedOnlyInStopclass` or review would catch it.
   - Fix: add a routing row (for example `module-route`: none/lym/lym, unread → lym) and an acceptance line for it.

3. **MEDIUM — D8 × the existing `darn-from-triage` row: the triage path still leaves the release to the orch.**
   - D8 flips `darn-from-note`, `motif-from-note` and `release-draft` to `lym` at `full`.
   - It leaves `darn-from-triage` alone, which is `orch` at `full`. Today `triage.go` asks that row and tells the orch to bundle and release.
   - So drafts that come from `[dobby triage]` lines still have an orch step, and with D5 the orch, now at its `off` behaviour, relays it.
   - Fix: flip `darn-from-triage` too, or state that `release-draft` alone covers triaged drafts and remove the orch line.

4. **MEDIUM — D8 × D6: the sweep can bundle a live ruling note into a task.**
   - Ruling notes are filed as `enhancement`, and triage covers `enhancement` at `full`.
   - D8's skip list does not name `Decision for &lt;slug&gt;:` notes. Neither `role-triage.md` nor the triage agent's stencil mentions them (the grep found nothing).
   - A ruling note for a task that is still running, past `beam.triage_wait_h`, can be drafted and released as a task before D6 prunes it after the landing.
   - Fix: add ruling and decision notes to D8's skip bound.

5. **MEDIUM — D10 × D3: the module's own hold may loop back to it.**
   - `orchroute.Asker` also resolves where the hold notice goes. Its doc says "a post to the caller's parent and a hold notice both use it".
   - D10's module runs `lym tender pause --hold` for a run at `full`. D3 does not say whether that hold notice counts as a run's post, which would reroute it to the module itself, or as a "no run's agent" caller, which sends it to the orch.
   - If it reroutes, the module mails the orch about its own hold, or loops on it.
   - Fix: D3 should state that a caller signed as the module is never rerouted.

6. **MEDIUM — D2 × D3 × D12: "is a creel receiver" does not mean the module is alive.**
   - A program stays a receiver once it has read. D3's fallback to the orch therefore never fires after the first read.
   - If a beam's dobby has crashed, or has exited because its worktree is gone, posts sit in a mailbox nobody reads.
   - D3's bound ("a fault in the module never widens…") holds, but the run stalls silently, and D12's drain only runs while the dobby lives.
   - Fix: state which chase or knock-off covers unread module mail. This is related to the Open risks line on question chases, but wider: it also covers halt notices and hand-ons.

**Pairs checked**

| Pair | Result |
|---|---|
| D2 × D3: read at start, fallback before the first read | held |
| D2 × D3 × D12: dead or exited dobby | broken (finding 6) |
| D3 × D5: dobby-originated lines | broken (finding 1) |
| D3 × D10: the module's own hold notice | broken (finding 5) |
| D3 × D12 × Constraint: level test | broken (finding 2) |
| D3 × D11: question at `full` | held |
| D3 × D11: chase of the question | open, already under Open risks |
| D4 × D3: the orch's `--reply` is not rerouted | held |
| D4 × D10: `held` verdict mailed vs module holds | held (D4 defers to D6–D11) |
| D4 × D11: relay of answer and escalate | held |
| D4 × D5: per-item instruction replaces the role text | held, apart from the lines in finding 1 |
| D5 × D8: the orch's Releasing notes pass is removed | held for notes; triaged drafts broken (finding 3) |
| D6 × D7: both remove notes, with different bounds | held |
| D6 × D8: ruling notes in the sweep | broken (finding 4) |
| D6 × D12: `none` below `full` | held |
| D7 × D8: tidy removes a note the triage agent is bundling | race, LOW: the merge of a removed note fails; neither decision states the order |
| D8 × D9: dead-code notes are `enhancement` and covered at `full` | held |
| D9 × red-first gate | held |
| D10 × `budget-accept` / `accept-held` rows unchanged | held |
| D10 × D12: hold read at the hand-on's level | held |
| D11 × measurement fragment: older-commit checkout | held (the answerer hands it on) |
| D12 × D11: in-flight verdict re-checked | held |
| D13 × D5 | held |

**Acceptance criteria and Constraints against the decisions**

- The `stopclass` acceptance line lacks the routing row from finding 2, and its rows omit `darn-from-triage` from finding 3.
- The D5 `RenderRoleFile` line holds.
- No acceptance line covers the dobby-line routing in finding 1.
- The `PATTERN-autonomy-table` Constraint is contradicted by D3 (finding 2).

**Tool calls**

1. A grep of `role-triage.md`, the triage agent's stencil, `triage.go` and `actions.go` for ruling-note handling and the `darn-from-triage` row. My context lacked both whether triage skips `Decision for` notes and that row's definition.
