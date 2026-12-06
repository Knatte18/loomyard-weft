```yaml
lens: walkthrough
outcome: reported
```

Lens: walkthrough — I ran one concrete case through each decision's mechanism, step by step.

**Decisions walked:**
- D1, a `[dobby report]` batch handed to the module in process: the module mails the orch the line marked "for information". Purpose met.
- D2, a beam's dobby reading `<sn>:<slug>:AUTONOMY` at its start: creel then takes the name as a receiver (fold.go `applyRead`). Purpose met.
- D3, a run agent's `lym creel post --parent --expect-reply` at `full`: the question reaches the module. The asker's run does not wait for the reply, and no chase or knock-off ever reaches the question. Purpose missed.
- D3, a halt notice through `NotifyFrom`, and a hold notice through `NotifyAsker`: neither post carries a run slug, so the rule never applies and the post reaches the orch bare. Purpose missed.
- D4, a question at `halts`: the module forwards it to the orch, the orch replies to the forward, and the module replies to the original id, which it holds because it read it (verbs.go `ReplyWith`). The relay works. The asker's end state is broken by the D3 hold finding.
- D5, an orch raised to `full` mid-run: the next item arrives with its instruction, and no re-render is needed. Purpose met.
- D6, a `Decision for x:` note whose task x is `done`: the module removes it. "Landed" is read as the board's `done`, which also covers an entry marked done by hand. Purpose met, with a small gap.
- D7, the tidy agent at `full` removing a note whose work a landed commit did: the stencil allows it. Purpose met.
- D8, an old upkeep note: the sweep hands it to the triage agent, which makes a draft, and the module releases the draft with `depends_on`. Purpose met.
- D9, a tidy agent's dead-code note filed as `enhancement`: no red-first gate applies. Purpose met.
- D10, an arbiter hand-on with no open option at `full`: the module holds the run and posts the held line. The stated reason the follow-up hold notice reaches the orch is wrong, though the outcome stands (see the third finding). Purpose met.
- D11, a measurement question at `full`: the answerer relays its answer through D4. The asker no longer waits for the reply (same as the first finding). Purpose missed.
- D12, the level dropped to `off` with an item in the mailbox: the item goes to the orch with the `operator` instruction. Purpose met.

**Findings:**

1. **BLOCKING, design — D3, D11, `decision-record.md` D3.** A question rerouted to the module ends the asker's turn instead of holding it.
   - Step 1: the asker posts with `--expect-reply`, and the receiver is the module's program.
   - Step 2: the runner's reply hold asks `AwaitsReply` about the asker's strand. That call counts only open questions, and `isOpenQuestion` requires a strand holder. The source states it: "A question a program holds is never chased, so it is not counted".
   - Step 3: the probe answers false, so `holdForReply` does not hold the turn end. The run ends or goes on to its gate before the module's relayed reply arrives.
   - The record states no remedy for this, such as the module forwarding the original message with creel's `forward`, or the probe counting program-held questions.
   - Evidence: internal/creelengine/verbs.go:1052-1074, internal/creelengine/chase.go:46-58, internal/shuttleengine/replyhold.go:25-53, internal/orchcli/… `runner.SetReplyProbe(creelcli.AwaitsReplyProbe(location, loomProgram))` at internal/loomcli/wiring.go:722.
2. **BLOCKING, design — D3 (chase and knock-off), Constraints line on `chase.go`.** At `full`, an unanswered question that was rerouted and forwarded never reaches its knock-off.
   - The module holds the original, so creel never chases it and `OpenQuestions` never lists it.
   - The forward to the orch is signed by a program, and `isOpenQuestionOfThisHub` requires a strand sender. So the dobby's `Questions` seam, which works through `agentQuestions` by the asker's slug, never sees either message.
   - D3's claims that "the chase of a rerouted question reaches the module" and that the knock-off "still sees the question" are both false.
   - Evidence: internal/creelengine/chase.go:55-57, internal/creelengine/sweep.go:196-198, internal/beamcli/dobbydeps.go:1050-1060,1111-1119.
3. **MEDIUM, design — D3's condition "the post carries the run's task slug", and D10's last bound line.** Several notice paths carry no slug, so D3's rule never reroutes them.
   - These notices are signed by programs such as LOOM, so the sender name holds no task slug. The only slug they can carry is `PostTags.Run`.
   - `NotifyParent` and `NotifyParentHalt` set that tag. `NotifyFrom`, which serves a run whose pair is absent, sets none, and neither does `NotifyAsker`, which serves the hold notices.
   - Those notices therefore reach the orch bare at `halts` and `full`.
   - D10's reason for its hold notice reaching the orch, "signed as the module", is also wrong: the runner's notifier signs as `loomProgram` with no tags. It reaches the orch only because it carries no slug.
   - Evidence: internal/orchcli/notify.go:54-57, 62-64, 117-118; internal/loomcli/wiring.go:718-721.
4. **LOW, consistency — D6.** "Landed" has no named source.
   - The board's only matching status, `done`, also covers an entry marked done by hand. So D6 also removes the ruling notes of a task that was closed without landing.
   - Evidence: internal/boardengine/store.go:546-547.

**Tool calls:**
1. internal/orchcli/notify.go:40-100 and 160-186, to see which notice paths carry a run slug. My context held only the function names.
2. internal/creelengine/verbs.go:1052-1076 and grep for `ReplyProbe` in shuttleengine, to see how an asker's wait reads a question the module holds. Neither was in my context.
3. internal/shuttleengine/replyhold.go:1-60, to see what a false probe does to the asker's turn end. It was not in my context.
4. grep in boardengine for the landed or done status, for D6's landed reading. It was not in my context.

I created no throwaway repository.
