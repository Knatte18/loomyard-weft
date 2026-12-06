```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change the diff makes, I looked for everything that reads, calls or describes it, and checked whether the diff left any of those wrong.

**Per change: what I found, and whether the diff covers it**

1. **Closed-scope route for the parent's calls** (`lym loom decision rule`, `decisionWayScopeClosed`, the Bouncer's notice and reason, the Darn-Write stop, the orch role files, the parent directive, the autonomy post):
   - Covered: `decision.go` way forward, `bouncer.go` `noticeWayForward` and `escalationReason`, `darnwrite.go`, `orch-role.md`, `role-autonomy.md`, `role-code-review.md`, `role-run-calls.md` (the arbiter and Code-Review lines), `parent-directive-parent.md`, `autonomy-kind-run-post.md`, the darn fragments and template, and the verb list in `docs/overview.md`.
   - NOT covered:
     - `shedadapters/bouncerdecision.go` `answerRoute`, the escalation brief
     - `loomcli/parentreview.go` `parentReviewWayDecision` and the `parent-review answer` help
     - `role-landing-halts.md:29` and `landingshed/fixerrun.go:487` (Parent-Align after Code-Review)
     - `loomcli/doc.go:52,67`
     - the `decision.go:415` comment
     - `docs/overview.md:1457-1458,1476`
   - Correctly left as they are, since each is scope or work for a new task: `role-run-calls.md:139` (scope correction), `role-autonomy.md:125` (scope note), `sampler-template-agent.md:40` (scope change), the `websterengine/recordbatch.go` drop note, the plan-conflict ways forward in `wiring.go:1660` and `webster.go:38`, and `loom-rubric-code-review.md:146` (scope correction).
2. **Decision record gains a `## Rulings` section** (read by agents and reviewers):
   - Covered: `loom-discussion-spec.md`; `Validate` accepts an extra H2; `IdentityText` (so the subjects and drift snapshot readers are covered); `Citations`; the arbiter template; the darn texts.
   - NOT covered: the Code-Review rubric `loom-rubric-code-review.md:22-23` still calls every section other than Goal and the added entries "the writer's own claim … never the measuring stick", and does not mention rulings.
   - `burler-step-fix.md`'s fixer-report `Rulings` section is a different concept, so it is no finding.
3. **`ArbiterRuling.FollowUp` changes from a string to a struct, and `ArbiterNote` gains `Labels` and `InTaskProject`:**
   - Covered: `ReadArbiterVerdict` and its test, `SettleRulings`, `boardNoteFiler` and both of its callers, `FilingFailure`, the driver test, the arbiter template's verdict keys, and the change description's merge danger.
4. **`DecisionNoteTitle` removed from `shedarbiter.Deps`:**
   - Covered: no shedarbiter or loomcli reference to it is left.
   - The remaining uses in `orchengine/prompt.go`, `orch-role.md:249`, `loom-template-discussion.md:59`, `loom-rubric-discussion-review.md:99` and `darn-template-write.md:50,62` are the pre-record route. The change description keeps that route on purpose, so this lens raises no finding; whether the scope allows it is for the scope lens.
5. **`landingshed.Deps.Rulings` and the landing section:**
   - Covered: `completeSummary`, which serves both PR-Review and Finalize; the `landingdeps.go` wiring; envkit; `wiring_seams_test.go`; `loom-final-summary-spec.md`; the landingshed `doc.go`.
6. **New writers of the decision record** (`decision rule` and the arbiter recorder, both under the decision lock):
   - PATTERN-run-records' writer list covers the project record only. The pawl recipe has no Code-Review row, so neither new writer reaches a project record. No violation.
   - NOT covered: the overview's list of lock holders, `docs/overview.md:1476`.
7. **PATTERN declared changes:** the directive declares none, so there is nothing to land. Commit messages: no trailers are needed and none are present.

**Findings**

1. **MEDIUM**, class `consistency`, `internal/shedadapters/bouncerdecision.go:340`
   - The closed-scope escalation brief's `answerRoute` still tells the parent "File every other call as a board note for a new task with `lym board upsert` and kind note".
   - The same escalation's notice and reason, in `bouncer.go:1918-1947`, now name `lym loom decision rule`. The parent gets contradictory routes, and the brief still files a no-work note, which is exactly what the operator decision forbids.
   - The doc comment at lines 328-329 is stale too.
2. **MEDIUM**, class `consistency`, `internal/loomcli/parentreview.go:158`
   - `parentReviewWayDecision`'s way forward says "once the task's scope is closed, as from Code-Review on, file it instead as a board note for a new task". The `parent-review answer` help at line 369 says the same.
   - `role-code-review.md`, as the diff leaves it, says to record such a call with `lym loom decision rule`, so the Go refusal contradicts the role text.
3. **MEDIUM**, class `design`, `contracts/stencils/loom/loom-rubric-code-review.md:22-23`
   - The rubric tells reviewers that every record section beyond the Goal and the `Added after Discussion` entries is "the writer's own claim … never use them as the measuring stick". It never mentions `## Rulings`.
   - The operator decision says the run's reviewers read the ruling there, and the arbiter template dropped its line that a re-run reviewer "raises the same finding again".
   - As written, a reviewer would treat an arbiter's or parent's ruling as the writer's own claim and re-raise the ruled finding.
4. **LOW**, class `consistency`, `contracts/orchrole/role-landing-halts.md:29` and `internal/landingshed/fixerrun.go:487`
   - For a Parent-Align stop after a Code-Review round, which is inside the closed span, both still say to file the call as a board note for a new task.
   - The call there is a call on how the run goes on, which the operator decision routes through a ruling ("the parent orch's own closed-scope calls follow the same route").
5. **LOW**, class `consistency`, `internal/loomcli/doc.go:52,67`, `internal/loomcli/decision.go:415` and `docs/overview.md:1457-1458,1476`
   - The package doc still says the closed-scope refusal "names a board note for a new task". The `scopeClosedRefusal` comment and overview line 1458 still say a later call "becomes a board note for a new task".
   - The caller-rule paragraph and the overview omit `decision rule`, which takes the same callers.
   - The overview's list of decision-lock holders, "`add`, `replace`, `store` and the review carry-over writer", omits `decision rule` and the arbiter's ruling recorder.

Tool calls:
1. Grepped contracts for `Rulings`, the rubric's record wording, the PATTERN-run-records writers, the loomcli doc and overview verb lines, and stale "note for a new task" text. The manifest had not searched beyond the diff's own files.
2. Read the loomcli `doc.go` decision paragraph, overview lines 1450-1476, the burler-step-fix `Rulings` lines, the full stale-wording grep and the arbiter note docs, to place the hits from call 1.
3. Read `bouncerdecision.go` `answerRoute`, `parentreview.go` lines 150-160 and 360-372, `role-run-calls.md` lines 130-142, `sampler-template-agent.md` lines 34-42 and `role-landing-halts.md` lines 24-30. These are the context of the stale hits, which the manifest did not hold.
4. Read `pattern/PATTERN-run-records.md`, rubric lines 136-150 and `fixerrun.go` lines 478-490, to judge the writer-list rule and the remaining hits.

I created no throwaway repositories.
