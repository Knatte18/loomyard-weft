```yaml
lens: code-scope
outcome: reported
```

Lens: code-scope. I traced each change in the diff to the goal points of the board entry and checked that each goal point is built.

**Goal points** (from `## Goal`; the record holds no `Added after Discussion` entries):
- **G1:** lym posts each `settle: operator` halt to the orch's Slack channel, keyed by `halt:`. This takes in the merged body's D7 post and D8 mention.
- **G2:** the dobby chases a run stalled past `beam.halt_chase_min` with a post. This is the merged body's D10, which names three stalls: a halt, an agent's open question in creel, and a dead driver. Under `full` it adds the stall post.
- **G3:** lym warns when severe halts would arrive with the orch's Slack button off (D12).
- **G4:** the reminders of an open severe post. This is from the Seen section's "Not built" list (D8).
- **G5:** role rule: the orch relays only the severe halts it classifies itself, and never a `settle: operator` one.
- **G6:** role rule: while the orch's Slack button is off, it relays those halts and each severe stall post in its pane.
- **G7:** role rule: under `full`, the orch leaves a halt with no settling action open to the stall post.

**Per change:**
- `internal/battencli/dobbynotice.go` `childHalt` and `ChildReading.Halt` (with its test): forced by G1 and G2, which need the halt facts.
- `internal/dobbyengine/severe.go` `severeRun` operator post, `SevereState.Posts` and `saveSevere`: G1.
- `severe.go` `readStall`, `chaseStall`, `chaseLine`, `stallPostLine` and `decisionAfter`: G2.
- `severe.go` `warnSlackReach` and `State.SlackReachWarned`: G3.
- `waitreminder.go` `openSeverePosts` and `remindOfSeverePosts`: G4.
- `config.go`, `keynames.go` and `template.yaml` for `beam.halt_chase_min`, with the `config_test.go` rows: G2.
- `slackengine` `severemention.go` and the `outbound.go` mention, with the `inbound.go` `Hub.MentionWindow` field and the `slackcli/wiring.go` window: G1 (the D8 mention).
- `beamcli/dobbydeps.go` `severeDeps`, `slackProgramPost`, `dobbySlackReach` and `decisionRecordedAfter`: forced wiring of G1 to G3.
- The `loop.go` tick call and the `Deps.Severe` field: forced wiring.
- The `seam_enforcement_test.go` allowlist: forced by `severe.go` importing `stopclass`.
- The `dobbyengine/doc.go` and `slackengine/doc.go` paragraphs: forced docs.
- `role-autonomy.md` relay rule: G5.
- `role-autonomy.md` slack-button paragraph: G6.
- `role-autonomy.md` Full autonomy line: G7.
- `role-autonomy.md` `## Chases` section: forced by G2, since the orch must read the new `[dobby chase]` line.
- `role-autonomy.md` line "Never open any other line with `[operator] severe halt`": forced by G1, because the relay mentions the operator on that prefix.
- `docs/research/orch-unattended-rules.md` `## Built since`: a forced doc update.

No change traces to no goal point.

**Per goal point:**
- G1: built by `severe.go`, `severemention.go` and `outbound.go`.
- G2: partly built. The halt chase, the dead-driver chase and the `full` stall post are built; the creel open-question chase is not (finding 1).
- G3: built by `warnSlackReach`.
- G4: built by `remindOfSeverePosts`.
- G5, G6 and G7: built in `role-autonomy.md`. No other orch role text carries the old "relay every severe halt" wording.

**Findings**

1. **MEDIUM**, class `scope`, location `internal/dobbyengine/severe.go:398-437` (`readStall`).
   - **Summary:** G2 asks to build the merged body's D10 stall chase. D10 names three stalls, including "an agent's open question in creel … keyed `question-&lt;id&gt;` by its creel id". The diff builds only the halt and dead-driver stalls, so the question chase and its `full` severe post are missing.
   - **No license at the base:** the record holds no `Added after Discussion` entry dropping it. The exclusion rests only on the writer's claim in `_lym/landing/summary.md` ("Design decisions": a probe "which does not exist yet").
   - **The claim is only partly true:** `internal/creelengine/chase.go:49` `isOpenQuestion` already tells an open question apart from an unread reply. The base lacks only an exported probe built on it. `internal/creelengine/verbs.go:1089-1100` `AwaitsReply` combines the two cases inline.
   - **Evidence:** the merged body's D10 (Bolt `cb2ca43c0f~1:decision-self-healing-autonomy.md`, "### D10" bullet 2, and the D10 criterion "for an agent's open question in creel"); `docs/research/orch-unattended-rules.md`, last line of the diff, which records the gap.
   - **Fix:** either add the question stall, keyed `question-&lt;id&gt;` and ended by its answer or settle, through an exported open-question probe over `isOpenQuestion`; or defer the omission to the parent for a ruling rather than leaving it as the writer's own call.

Tool calls:
1. A grep of `contracts/orchrole/` and `glossary.md` for severe-halt relay wording outside `role-autonomy.md`, to check whether G5 to G7 needed edits in other orch role texts; the manifest covered only `role-autonomy.md`.
