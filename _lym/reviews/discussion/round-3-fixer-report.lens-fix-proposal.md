```yaml
lens: fix-proposal
outcome: reported
```

Lens fix-proposal: challenge the reviewer's F14 proposal as the fixer carried it out. F13 was disputed, so this lens does not cover it. I made no throwaway repositories.

**1. MEDIUM. After the operator acts, the held run stays halted and no one re-launches it.**
- Changed text: D3's new bullet "The operator takes the step, closes the user note done and lifts the hold with `lym tender resume <slug>`."
- Case: a launch that tenter refuses starts no session. `lym tender resume <slug>` lifts the pause entry and gives one line only to "each session the pause interrupted". It does not re-launch a halted shed run.
- The run's halt still carries `settle: operator`, and D3 also says "A halt stamped `settle: operator` is no stop the orch settles".
- Result: after the approval and the resume, the run stays at its `operator-step` halt and no part of the design restarts it. The proposal's flow (hold, then the operator acts, then other work goes on) ends with the run stuck.
- Evidence: `lym tender resume --help` ("Each session the pause interrupted gets one line to carry on"); the D3 sentence quoted above.
- The way forward also needs to name the command that re-launches the run, such as `lym loom resume` in the run's worktree.

**2. MEDIUM. Proposal item (3) widens the entry from operator-only steps to every `operator` verdict, and sends those items out as knock-offs that are not stops.**
- Changed text: the new paragraph after D6's verdict list, "Every instruction to put an item to the operator names the channel by the item's level. At `full` it is a knock-off post to Slack, opening with `slackengine.KnockOffPrefix` … and a user note on the board", together with the D7 and D8 edits that point to it.
- Case: the operator sets `note-to-task@full: operator`, or `tidy-remove-note@full: operator`, to keep those steps for themselves. From then on, every triage line or tidy report makes the orch post a Slack knock-off and file a `user` note.
- These are judgement items. They are not steps only the operator's terminal or hands can take, which is what the parent's entry covers ("a step only the operator can take, such as lym tenter approve"). The notes themselves are already on the board.
- The knock-off format is reserved for a stop of a run:
  - `slackengine.KnockOffPhrase` "names a knock-off: a stop that waits for the operator" (`internal/slackengine/knockoffmention.go:21-22`).
  - `KnockOffPrefix` is followed by "The slug follows it, then the stop's key" (`knockoffmention.go:31-33`), and the Slack relay's knock-off header and reminder parsing (`internal/slackengine/knockoffthread.go:40-45`) read the slug and key from it.
  - A note item has no run slug or stop key, so the post misuses that format.
- The channel works only while the orch's Slack button is on (`lym slack --help`: the relay posts "the orchs' mail for SLACK to their channels" and "runs only while some orch of the hub has its button on"). With the button off, the orch's post reaches no one, and the instruction names no fallback, unlike D2's knock-off, which also goes to the orch while the button is off.
- Narrowing item (3) to the entry's own scope, a step only the operator's terminal or hands can take, removes all three problems.

**3. LOW. The D3 criterion checks the halt's class inside a dobbyengine test, where the class is an input the test sets itself.**
- Changed text: "one tier1 `internal/dobbyengine` flow test … checks the halt's class is `operator-step`".
- The class is stamped by `classOf` in `internal/sheddriver/stopidentity.go`. A dobbyengine flow test receives the halt stamp as a faked child reading, so this check passes by construction and does not cover the new `classOf` case.
- That case needs a row in a sheddriver test.

**Checked and holding:** a hold on the run does not keep back the halt's Slack knock-off. In `internal/dobbyengine/knockoff.go`, the halt post (the block after `next.Posts = openPosts(...)`) runs outside the `pause.Covered` branch, so a run covered by its pause record still gets its `settle: operator` halt posted once.

Tool calls beyond my context:
- Read `holdKnockOffs` and the `knockOffs` order in `internal/dobbyengine/loop.go`, to check whether a hold suppresses the halt's Slack post. My context did not hold the post path or the tick order.
- Read the halt post block in `knockoff.go` (lines 395-432) and the tick sequence in `loop.go` (lines 860-895), to confirm the post sits outside the covered branch. My context showed only lines 360-395.
- Read `lym tender resume --help`, to check whether lifting a hold re-launches a halted run. My context held only the pause help.
