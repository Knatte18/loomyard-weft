```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced each change in the diff to the Goal points of the decision record and checked whether any Goal point is left unbuilt.

**Decisions (Goal points; the record has no `Added after Discussion` entries)**
- G1: give the review rounds and the fix rounds the later rulings that bear on a finding. The alternative is to mark the earlier circling decision as narrowed when `lym loom decision rule` records a ruling.
- G2: a ruling's premise was not checked when the ruling was recorded.

**Per change**
- C1, the snapshot records ruling digests at a round's start (`roundsnapshot.go` `RulingDigests`, `rulingDigest`, `rulingDigests`; `burlerreview.go` `recordRoundStart`): traces to G1.
- C2, the round context lists the rulings recorded since the previous round started (`roundcontext.go` `rulingsSincePreviousSnapshot`, the `BuildRoundContext` field; `roundcheck.go` `RoundContext.Rulings`): traces to G1.
- C3, the review prompt lists those rulings and adds `narrowedByRulingMark` plus the closing "A ruling wins" line (`prompt.go`): traces to G1, review side.
- C4, the `discussionparser.RecordedRulings` reader: forced by C1 and C2, which need to read rulings by path.
- C5, doc updates (`burlerengine/doc.go`, `discussionparser/doc.go`, `rulings.go` header, `shedadapters/doc.go`): forced by C1–C4.
- C6, test rows (`prompt_test.go`, `roundcontext_test.go`, `roundsnapshot_test.go`): forced by C1–C3.
- No change traces to nothing, and no `Pattern-Departure:` trailer appears in the range.

**Per decision**
- G1, review rounds: built by C1–C3.
- G1, fix rounds: built only indirectly. A fixer sees a ruling only when the next review quotes it in a carried finding's `fix`.
- G2: no change builds it. The change description declines it.

**Findings**

1. LOW, scope, `internal/shedadapters/roundcontext.go:191`. G1's fix-round half is covered only for a ruling recorded before the next review starts. A ruling recorded while round N's review or fix is running reaches neither round N's fixer nor any other agent until round N+1's review.
   - `decisionRuleVerb` (`internal/loomcli/ruling.go:121-140`) writes the ruling and commits it without sending any notice to live runs.
   - Only `add` and `replace` call `notifyLiveRuns` (`internal/loomcli/decision.go:9`, `:601`).
   - The fix step's parent ruling rule acts only on "a message from your parent, or a decision notice" (`contracts/stencils/burler/burler-step-fix.md:98`).
   - The snapshot window gives round N+1's review the ruling but never round N's fixer.
   - The change description says "The fixer reads only the review it fixes, so it gets the ruling through the carried finding's `fix`", which does not account for this case.
   - Fix: either have `decision rule` send the live-run notice that `add` sends, or state the gap in the change description as accepted.

2. MEDIUM, scope, `internal/burlerengine/prompt.go:445`. G2 is declined in the change description on the ground that "The fix step already tells the fixer to flag a ruling whose premise the code shows false instead of carrying it out". On the path this diff adds, that ground does not hold.
   - `narrowedByRulingMark` tells the reviewer to "resolve the finding when they leave nothing to build" (`prompt.go:445-446`).
   - The closing line says "A ruling wins over an earlier call … an in-scope call by the parent included" (`prompt.go:580`).
   - A ruling that leaves nothing to build therefore closes the finding at review. No fixer ever receives it, and the premise check in `burler-step-fix.md:106-107` never runs.
   - That is the issue's own case: the ruling's premise "turned out to be false". It was caught only because the fixer met the ruling itself.
   - So G2 is neither built nor validly accounted for.
   - Fix: either tell the reviewer to weigh the ruling's premise against the code before resolving or narrowing on it (and carry the finding when the premise is false), or correct the change description's G2 paragraph and leave G2 as an explicit gap for the parent.

**Tool calls**
- 1: `internal/loomcli/decision.go` header and the notice function list, to check whether `decision rule` sends a live-run notice. My context had `ruling.go` but not which verbs notify.

I created no throwaway repositories.
