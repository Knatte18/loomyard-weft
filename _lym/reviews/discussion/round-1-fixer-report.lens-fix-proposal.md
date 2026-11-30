```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review proposals the fixer carried out as proposed (fix-proposal lens).

1. **BLOCKING. D9, the sentence "A key stays there until the run's stop key or row moves on, including after the stall that covered it has ended" (from F4), combined with "A chase of a severe kind ... covers every later stall at that key".**
   Summary: a stall that ended still covers severe stalls at the same key, so a real re-halt goes silent.
   Evidence: suppose D4 chases an empty-guid attempt at a stop key. The orch runs `lym loom resume`, and the stall ends. The driver then hands back again at the same stop key with no stamp (a D5 stall) or with `settle: orch`. The stop key has not moved, so the kept key marks the new stall as covered. It is never chased and never posted as severe. Before the fix, `severeRun` rebuilt its memory each tick (severe.go:239-259), so this stall would have been chased.
   F4's proposal only asked that a less serious kind stay covered. The AC row matches that, testing only a slow kind after D4. The decision text widens it to every kind and so contradicts the Goal.

2. **BLOCKING. D13, "listed apart ... when any issue it carries, any comment imported into it or the comment it was split from has an author other than the login", and D10, "A note the agent splits from a comment carries that comment's issue number and author" (from F3).**
   Summary: for split notes and fresh notes, the author the trust check reads is written by the intake agent itself, and that agent reads text an outsider wrote.
   Evidence: D15 lets the agent upsert any new note. An outsider's issue or comment can tell it to record the token's login as the author, or to file a `bug` note that carries no issue at all. D13 then lists that note as trusted, and D14 starts it. F3's stated bound ("an outsider's issue never starts work") is still open. A sound check would take the author from `hubissues` by the recorded issue and comment number, never from the agent's upsert, and would leave any bug note the intake strand created with no issue for the operator.

3. **MEDIUM. D5, "A halt is a wait by design when the stop record the driver tracked it under carries the empty class, which `classOf` gives an awaiting stop that is no review or budget escalation" (from F1).**
   Summary: the empty class is not reserved for awaiting stops by design, so some genuine halts are exempted and never chased.
   Evidence: `classOf` also returns `""` for `driveActionRestep` and for `networkFailure(stop)` (internal/sheddriver/stopidentity.go:43-44). A network-failure hand-back that ends up halted with no stamp therefore counts as a wait by design. F1's premise, that a handed-back halt is never D5-chased, still holds for that path. The sentence also misstates what `classOf` does.

4. **MEDIUM. D5's declared-wait bullet "the raddle split approval: a `Raddle-Write` row whose raddle state holds a passing proposal at its current session ... and no approval record" (from F7).**
   Summary: the bullet also exempts perch mode, where nothing waits on the operator.
   Evidence: in perch mode no operator notice goes and "the run's split perch reviews it" (internal/loomcli/raddleverbs.go, `needsNotice` excludes `RaddleModePerch`). A perch review that stalls still satisfies `proposed_session == session` with no approval record, so D5, D6 and D8 never chase it. The proposal assumed every passing proposal waits on the operator.

5. **LOW. D7, "For a run whose autonomy is `true` or `full` the chase replaces the gate-hold notice" (from F18).**
   Summary: with the notice gone, nothing is sent while the chase is held or cannot send.
   Evidence: D9 says the chase is held by a pause and is only marked sent on success or `ErrNoOrchStrand` under full. A hold that the notice would have reported now produces no line during a pause, or under `true` when no orch strand is recorded. The record does not say this loss is intended.

Tool calls: none. My context already held every file and code excerpt cited.
