```yaml
lens: fix-proposal
outcome: reported
```

fix-proposal lens: I challenged the F6 change that was carried out as proposed, in D4's reminder bullets and D6's `scanThreads` bullet.

**[MEDIUM] The pause exemption reads as covering every post the dobby made itself, but it holds only for stall posts**
- Changed text: D4's first bullet says "No reminder goes while a pause record covers the run, since `holdKnockOffs` drops a held run's stall posts". That sentence sits under "A knock-off post it made itself", so it covers the `settle: operator` halt post too. The reviewer's proposal had the same wording: "but not while a pause record covers the run (holdKnockOffs)".
- Case: a run halted at a halt stamped `settle: operator`, with a pause record covering it. `knockOffRun` sets `next = holdKnockOffs(...)` and then, unconditionally, `next.Posts = openPosts(recorded.Posts, next.Stalls, haltKey)` (`internal/dobbyengine/knockoff.go:377-399`). `openPosts` keeps a post with no matching stall while `post.Key == haltKey` (`knockoff.go:478-486`). So the halt post stays open. `remindOfWaits` and `remindOfKnockOffs` (`internal/dobbyengine/waitreminder.go:185-264`) never read the pause record, so the halt keeps getting reminders while paused. Only stall posts drop, because their stalls are held.
- What follows: the text claims reminders stop for a paused operator halt when they don't. A reader of D6's two-case split could then route the answer to a paused operator halt older than 24 hours as top-level only, though its reminder thread still works.
- Fix: scope the sentence to stalls, for example "A stall's post gets no reminder while a pause record covers the run, since `holdKnockOffs` marks its stall held and `openPosts` drops it (`knockoff.go:443-487`)". Leave the halt post's reminders as they are.

Tool calls:
- Read `internal/dobbyengine/waitreminder.go:180-275` to check whether the reminder loop reads the pause record. My context held only lines 60-80 of that file.
