```yaml
lens: bound-breaker
outcome: reported
```

Task: bound-breaker lens. I attacked the record's bounds, guarantees and claims about existing code.

**Claims attacked**

1. D3: the original question settles once the knock-off line for it reaches the module. **Broken.**
2. D3: `isChaseable` stays as it is, so no chase line reaches the module. **Broken**: the dobby's own question chase reaches it.
3. D3: the dobby's knock-off reads open questions by the asker's slug, so it still sees the original. Held (`beamcli/dobbydeps.go:1051-1060` filters `OpenQuestions` by run, and the asker is a strand).
4. D3: creel's `forward` verb refuses a message the caller has read. Held (`creelengine/verbs.go:1124`).
5. D3 Bound: the sweep moves a stuck post to its fallback orch strand, so a dead or stuck module never strands a post. **Broken** for a fallback orch that was stopped after the post.
6. D3: a post from a beam or the prime itself resolves to the orch, while an absent pair's notice routes by its run tag. **Broken**: the two contradict each other.
7. D3: the only production caller of `dobbyengine.EnsureLive` is the orch's start. Held (`orchcli/start.go:401`).
8. D3 Bound: `lym loom decision add --by parent` still takes only an orch on the run's chain. Held.
9. D4: a question's forward carries no topic, so a later notice never returns it unread. Held (`verbs.go:275-277`: `supersedeLocked` returns early on an empty topic).
10. D4: the forward's run tag lets teardown drop unread forwards. Held (`verbs.go:1552`: `DropRun` drops unread mail by its `Run` tag).
11. D4: the module relays a reply to the original id. Held, since the module holds the original and the reply verb needs the holder (`verbs.go:343`).
12. D5: re-reading the draft before writing covers a race with an older orch. Held: a release the board refuses is dropped.
13. D6: landed reads from the run's own status, and a note whose status no longer reads stays. **Broken** in practice: the done-run clear removes that status.
14. D6: duplicates need equal titles and bodies, and the oldest is kept. Held.
15. D8: a tidy agent's upkeep `bug` note flows through the same steps. Held: `triage_types` defaults to `"bug"` (`dobbyengine/template.yaml:28`), and other types go through the sweep.
16. D10: a `settle: operator` halt is already posted to Slack as a knock-off. Held (`knockoff.go:363`).
17. D10: `budget-accept` and `accept-held` do not change. Held (`actions.go:181-188`).
18. D11: the launch enforces that the answerer posts nothing. **Broken**: the guard D11 lists does not refuse creel posts.
19. D12: an in-flight piecer or triage agent finishes under the rows it started under. Held.
20. Constraint: only `lym creel post --parent` and the hold notice use `orchroute.Asker`. **Broken**: more notices use it.
21. Constraint: `budget-accept` reads `none` at `full`, and `accept-held` is `held` there. Held.

**Findings**

1. BLOCKING · design · `_lym/discussion/decision-record.md` D3, the bullet "A forward the chases settle unanswered…" (≈ lines 128-130)
   - Summary: the knock-off line that D3 relies on to settle the original never reaches the module in two cases, so the asker's turn end stays held indefinitely.
   - At `halts`, no knock-off exists: `knock-off` reads `none` there (`stopclass/actions.go:271-273`).
   - At `full` with the orch's slack button on, the knock-off goes only to the Slack seam, and its orch copy is skipped (`dobbyengine/knockoff.go:617-627`). D1 hands the module only the Orch-seam lines.
   - Meanwhile the live module keeps marking the original every tick, so the new sweep never moves it.
   - The orch cannot answer the original either: it does not hold it, and the reply verb requires the holder (`creelengine/verbs.go:343`). The forward it did hold was settled unanswered by creel's chases.
   - The run stays stuck until its asker is removed.

2. MEDIUM · design · D6, "Landed reads from the run's own status… A note whose run's status no longer reads stays" (≈ line 233)
   - Summary: the run's status is removed soon after landing, so most ruling notes for landed tasks are never pruned.
   - `clearDoneRuns` removes a done run's records once its pair is gone and its notice is posted (`dobbyengine/donerun.go:13-31`; `battencli/cleanup.go:143-155`).
   - So D6 prunes only in the few ticks between landing and the clear.
   - It never prunes a note whose run was cleared before the module ran, or before the level was raised to `full`. That is the case the entry names.

3. MEDIUM · design · D3 Bound, "records in a new `PostTags.Fallback` the orch strand the post would have reached… moves such a post to its fallback orch strand" (≈ lines 143-148)
   - Summary: the fallback is fixed when the post is made, so it can name an orch that was stopped since.
   - Example: a beam orch is stopped while that beam's dobby is dead, and the sweep then moves the post to the stopped orch's strand.
   - `Destination` would pass such a post up to the nearest live orch (`orchroute/walk.go:112-127`).
   - Instead, `releaseGoneHolder` returns the moved post along its path. A program-signed halt notice then has no strand to return to and is journaled undelivered (`creelengine/sweep.go:249-258`), so it is lost.
   - Resolving the destination at move time would avoid this.

4. MEDIUM · consistency · D3, "a post from a beam or the prime itself… resolves to the orch as today" (≈ line 115), against the tier1 `orchroute` acceptance bullet
   - Summary: an absent pair's notice is posted from the beam's location, so the beam exclusion catches the very notice the acceptance criterion routes to the module.
   - `NotifyFrom` serves "a notice of a run whose pair is absent, which the run's beam worktree stands in for" (`orchcli/notify.go:59-63`).
   - `battencli/notices.go:32` posts a run's halt through `NotifyRunFromHalt` from the beam site.
   - D3 does not say which rule wins: the beam exclusion or the run tag.

5. LOW · consistency · D3, "`isChaseable` stays as it is, so… no chase line reaches the module" (≈ line 125)
   - Summary: once the original counts as an open question, the dobby's own question chase picks it up and reaches the module.
   - `readQuestionStalls` reads `OpenQuestions` (`knockoff.go:537-566`), and `chaseStall` sends the line through the Orch seam (`knockoff.go:604`), which D1 hands to the module.
   - That line asks the orch to reply to the original's id (`knockoff.go:668`), but the orch does not hold it, so the reply is refused (`verbs.go:343`).
   - D3 gives no disposition for this chase line.

6. LOW · consistency · Constraints, "Only `lym creel post --parent` and the hold notice use `orchroute.Asker`" (≈ line 413)
   - Summary: the claim is too narrow.
   - Through `NotifyAsker`, the reed OOM notice (`reedcli/oomnotice.go:60`) and the burler and webster runner notifiers (`burlercli/wiring.go:150`, `webstercli/wiring.go:207`) also resolve their orch with `Asker`.
   - D3's "each gains the run's slug when its notice is about a run" has to cover them as well.

7. LOW · design · D11 Bound, "the answerer posts nothing itself… Its launch enforces that… a shell guard refusing board, config and run verbs and git writes" (≈ lines 359-362)
   - Summary: the guard D11 lists does not refuse `lym creel post`, so "posts nothing" is held only by the stencil.
   - The answerer could post to the asker directly.

Tool calls:
1. Grepped `creelengine/verbs.go` for the reply verb's holder check, `supersedeLocked` and `DropRun`'s filter. My context lacked the reply rule and how supersede and drop treat the tags.
2. Grepped `beamcli/dobbydeps.go` for the knock-off `Questions` wiring, and `dobbyengine/template.yaml` for the `triage_types` default. My context lacked how the dobby filters open questions, and the default triage types.

I created no throwaway repository.
