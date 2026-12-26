```yaml
lens: code-affected-set
outcome: reported
```

Task: review the `code-affected-set` lens over `aa98c5d66..HEAD`, meaning what the diff's changes force outside the lines it touches.

**Affected sets, per change**
1. **Record approval moves from Discussion-Bouncer to Goal-Approval for a goal interview.**
   - Covered: `PastDiscussionApproval`, record ownership, interrupt policy, timing spans, `role-run-calls.md:107`, `docs/overview.md:2117`, `motif-recipe.yaml:144-150`.
   - Not covered: the `decision store` refusal (finding 1) and the `ApproveDiscussion` comment (finding 3).
2. **New last motif row.**
   - Covered: recipe tests, `motifRowNames`, and the discussion phase in timing spans.
   - Not covered: `docs/overview.md:1863` (finding 4).
   - No change needed:
     - `OperatorWaitRows` lists waits with no agent working, and Goal-Approval runs a session.
     - `loomPerches` lists only review rows.
     - `battencli/dobbynotice.go:246` is specific to Raddle.
3. **`motif.discussion.goal_interview`.**
   - Covered: `motif.yaml`, `keys.go`, `motif.go`, `docs/overview.md:2482-2489`, `board-entry-types-spec.md:30-32` and the discussion spec.
4. **`operator_settles_setting` on the Bouncer.**
   - Covered: `shed-recipe-spec.md:135-137` and the recipe comment.
   - Not covered: the interaction with `review_ask_parent` (finding 2).
5. **Goal, checks and budget in a record; approval by phrase.**
   - Covered: `board-policy-goal-spec.md:46,70-72`, `loom-discussion-spec.md:14-15,160-167`, `docs/overview.md:684,1886-1888` and `PATTERN-sole-parsers.md:25`.
6. **New stencils.**
   - Covered: embedded and registered in `stencils.go`; `PATTERN-stencil-ownership.md` is updated.
   - The phrase and verb names in `loom-template-goal-approval.md:46-67` match the verbs.
7. **Commits and trailers.**
   - No commit carries a trailer. I found no departure from a PATTERN entry in this lens that would need one.
   - I did not settle whether the `cmd/lym/filelength_test.go` change loosens a check, which would need `Loosened-Check:`.

**Findings**
1. **MEDIUM, `design`, `internal/loomcli/decision.go:1209`.** The `lym loom decision store` refusal gives a way forward that does not work at Goal-Approval.
   - It says to settle Discussion-Review, then re-run the verb once status shows the run "past Discussion-Bouncer without a stored record".
   - A goal interview at Goal-Approval already meets that condition, but its approval has not happened, so the same refusal comes back.
   - The text should name the Goal-Approval session for this case.
   - Evidence: `decision.go:1208-1209`; `contracts/recipes/motif-recipe.yaml:146`, where Discussion-Bouncer leaves storing to that row.
2. **LOW, `consistency`, `docs/overview.md:2486` and `contracts/specs/shed-recipe-spec.md:135-137`.** The docs say a goal interview's review awaits no parent, but `motif.discussion.review_ask_parent` can still make it ask one.
   - That key has each Discussion-Review round ask the parent orch to review the record.
   - Neither passage excludes the key, and I know of nothing in the diff that turns it off for a goal interview. It is off by default.
   - Evidence: `docs/overview.md:2422`; `contracts/orchrole/role-review-request.md:15`.
3. **LOW, `consistency`, `internal/loomcli/wiring.go:961-962`.** The `ApproveDiscussion` comment is out of date.
   - It says the seam "copies the discussion decision record onto the run's board entry" on Discussion-Bouncer's approved settle.
   - The seam now takes `GoalInterview`, and for a goal interview the storing is left to Goal-Approval.
   - Evidence: `wiring.go:964-965`; `motif-recipe.yaml:146`.
4. **NIT, `consistency`, `docs/overview.md:1863`.** The text says the `Motif` block runs "`motif-recipe.yaml`'s Discussion rows", but the block now also holds Goal-Approval.
   - Evidence: `motif-recipe.yaml:21,148`.

**Tool calls (6), no throwaway repository created**
1. Grep for Discussion-Bouncer references: it failed on a bad pathspec and returned nothing.
2. Grep for goal-approval prose, plus the changed-file list: the grep failed the same way. The file list was needed because my context held only the count.
3. Grep for approval and escalation prose: it failed the same way.
4. Rerun of 1 and 2 with a valid pathspec: my context had no repository-wide list of references. The Discussion-Bouncer list was cut at 110 lines.
5. Rerun of 3, narrowed: my context lacked the docs and role files that describe escalation and `review_ask_parent`. Output was cut at 120 lines.
6. Row-name and setting readers, `OperatorWaitRows`, and spans of `decision.go`, `wiring.go` and `overview.md`: my context held only summaries of these, not their wording.
