```yaml
lens: leanness
outcome: reported
```

Task: review the decision record and support log through the leanness lens, looking for content to cut or move.

1. **LOW — Constraints, the five PATTERN bullets (`PATTERN-github-auth`, `-stencil-ownership`/`-engine-parity`, `-config-key-names`, `-refusal-way-forward`, `-tolerant-records`).** They restate repo rules the plan writer already gets, and they repeat what D2 and D5 say.
   Evidence: D2 already says "renders the parent and edit directives" and "every engine launches it with the same skills, guards and directives". D5 already says each refusal names its way forward.
   Fix: cut the bullets, or keep only one that names an entry the design leans on in a way that is not obvious. The completeness test passes, because each rule also sits in the decision that needs it.

2. **LOW — Constraints repeat decision text.** Say it once.
   - The `commitDirty` bullet repeats D8's second paragraph almost word for word.
   - The `IsRunAgentSession` bullet repeats D5's Rationale.
   - The `hubissues` "reads no author today" bullet repeats D1's premise.

   Fix: keep each fact in one place, either the Constraint or the decision, and cut the copy.

3. **LOW — Auto-mode assumptions.** Each bullet restates a pick already stated in full in D7, D3, D6 and D8 and in the ledger (Q1 to Q7).
   Fix: shrink the section to a pointer, for example "Every pick in D3, D6, D7 and D8 that names a default, placement or release rule is an auto-pick; see the support log's Question ledger." The section must exist, but it need not repeat values that can then drift apart.

4. **MEDIUM — Open risks.** The only entry repeats D7's own Bound ("held by the role text and review: the board's task guard admits the orch") and adds only that the event record shows each task.
   The prompt reserves Open risks for questions only the parent can settle: an outdated entry, a conflict with another run or a parent commit, or doubt about what the task is for. This entry is none of those, so it will raise a false `decision` item at Discussion-Review.
   Fix: drop it. If the "event record shows each task" point matters, add that clause to D7's Bound.

5. **LOW — Notes for the plan writer, second bullet.** The bullet on board-tidy's wiring in `internal/beamcli/dobbydeps.go` (`runnerAgentShuttle`, `NotifyFromScoped`) is a list of code read, which the spec puts in `relevant.md`, not the decision record.
   Fix: move it into `relevant.md` as an entry for `internal/beamcli/dobbydeps.go`. The `hubevents` absolute-path hint can stay as a note.

6. **LOW — D7, last line before Bound.** "Under `true` and `false` … a `[dobby triage]` line reaches it only under `full`" repeats D6, which already limits the line to `full` bug notes and the prime's dobby.
   Fix: cut it from D7.

7. **LOW — D9 Rationale, second clause.** "a row-by-row status write would flood the record…" repeats the bullet that already excludes those writes. The reasoning is also in the support log's Rejected alternatives.
   Fix: cut it from the record, since the support log keeps it.

8. **MEDIUM — D7 and D9, outside the leanness lens.** D7 says a note left un-triaged "is named in the event record with why". Leaving a note changes nothing on the board, though, and D9 records events only at verbs and dobby sites. No verb or choke point writes that line.
   Fix: either name the verb or flag the orch uses to record a no-change triage choice, or cut the claim from D7.

The support log is lean enough. Turn 2's restatement of the design picks belongs there, and Rejected alternatives holds only reasoning, nothing the plan writer needs.

Tool calls made: none; my context held everything this lens needed.
