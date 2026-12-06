---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed-differently
    reason: The proposed refusal of a type label in a follow-up's labels is not made. The board's type labels come from the board config at run time (boardengine.Config.Types), and no symbol importable from loomengine declares them. The reader refuses a blank label instead, and a ruling with a blank label now fails before the rulings are committed.
  - id: F11
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed
  - id: F15
    disposition: fixed
  - id: F16
    disposition: fixed
---

F12 is a `decision`-class finding held by the parent; this report leaves it out.

## Changes

Each commit holds one finding or one group of findings that share a changed file.

- F1, `6bc7ad545`: the Code-Review rubric names the record's `## Rulings` section.
  A finding a ruling settles is not raised again unless the diff changed the code the ruling names, and a ruling never widens the scope.
  The rubric calls the record's other sections the writer's own claim, `## Rulings` apart.
- F2, `7453946b1`: `answerRoute` tells the parent to record every other call with `lym loom decision rule <slug> --by parent` and to file only outside work as a board note in the task's project.
  Its doc comment and the escalation-brief assertions in `bouncer_decision_test.go` follow.
- F3, `a93e97ec7`: `parentReviewWayDecision` and the `parent-review answer` help route a closed-scope call to `decision rule`.
  The `TestParentReviewAnswerVerb` assertion follows.
- F4 and F7, `8ba6fc546`: `discussionparser.CheckRulingsKept` reports each ruling block of the prior record that a replacement drops or changes.
  `replaceFileRefusal` refuses such a `--from` file with the new `replaceWayRulings` way forward.
  The `loomcli` package doc, the `scopeClosedRefusal` comment and `docs/overview.md` name `decision rule` as the closed-scope route, and the overview lists `rule` and the arbiter's ruling writer among the decision-lock holders.
- F5, `d92571215`: the `arbiterVerb` table test, now `TestArbiterVerb_RecordsNotesAndRulings`, has a row of a resume carrying one ruling with a follow-up.
  It asserts the recorded ruling's finding, call and `arbiter` label, and the filed follow-up note (title, in-task-project flag, labels).
  A second row has `RecordRulings` fail: it asserts exit 1, the hand-back way forward and no note filed.
- F6, `b5e235447`: `role-landing-halts.md` and the `fixerrun.go` way forward route a closed-scope call to `decision rule`.
  The same file's twin sentence at the Finalize escalate bullet changed too.
  The three `landingshed` tests that asserted the old text follow.
- F8, F9, F11, F14, F16, `66795a2a1`:
  - the open-scope refusal of `decision rule` says where the run stands and that its scope is open, with `no row` for a run with no status file;
  - a write refusal (a malformed marker set) names `decisionWayRuleWrite`, and only a commit failure keeps the fabric-commit way forward, through the `errRulingCommit` marker;
  - `--finding` is trimmed once, before it feeds the ruling ID and the stored finding;
  - `TestDecisionRuleVerb` checks that the landing section opens with its heading and holds the ruling's line, not the whole text;
  - the stand-alone subtest is gone, and each refusal row asserts an empty landing section;
  - a row with a malformed Rulings section pins the F9 way forward.
- F10 and F15, `aece2a41f`: `ReadArbiterVerdict` refuses a follow-up with a blank label and a verdict that rules one finding twice, naming both ruling numbers.
  Rows of `TestReadArbiterVerdict` pin both.
  F10 is fixed differently, as the front matter says.
- F13, `f1cb04011`: the `RecordLanding` comment is restored to its two base lines.

### Red-checks

I broke the covered code in the working tree, ran the tests through `lym gate test` on their packages, saw each fail, and restored the code.
`git diff` then showed only the intended changes.

- `TestArbiterVerb_RecordsNotesAndRulings`: with the `SettleRulings` call removed from `arbiterVerb`, both ruling rows failed (no note filed, no ruling recorded).
- `TestCheckRulingsKept`: with the changed-block comparison always true, `identical records` and `an added block` failed.
- `TestDecisionReplaceVerb_Refusals/RulingDropped`: with the `CheckRulingsKept` call in `replaceFileRefusal` never firing, the replace was accepted and the row failed.
- `TestReadArbiterVerdict`: with the duplicate check and the blank-label check disabled, `two rulings on one finding` and `a follow-up with a blank label` failed.
- `TestDecisionRuleVerb/MalformedRulingsSectionNamesNoCommit`: with the write error given the fabric-commit way forward, the row failed.
- `TestDecisionRuleVerb/ParentRulesOnAClosedScope`: with the landing section's lines dropped, the narrowed check failed.
  It also covers the trimmed `" D2 "` finding, whose ID differs without the trim.

The reworded assertions of `TestBouncer_DecisionEscalation`, `TestParentReviewAnswerVerb` and the three `landingshed` tests were red against the old text when the gate ran before their update, and green after.

After the final edits the gate ran green on `loomcli`, `discussionparser`, `loomengine`, `shedadapters` and `landingshed`.
`lym loom lint-comments` passes.

## Self-check

- fix-code-correctness: no findings.
  It noted outside its lens that `answerRoute` renders a double space for an empty slug, as its neighbouring lines already do.
  It also noted that the `no row` fallback of the open-scope refusal has no test row.
  Neither is a regression, and neither is fixed.
- fix-consistency, LOW, `docs/overview.md` `decision replace` paragraph still named only carry-over blocks: fixed (`ec8d3bc3c`).
- fix-consistency, LOW, `internal/discussionparser/doc.go` did not name `CheckRulingsKept`: fixed (`ec8d3bc3c`).
- fix-proposal: no findings.
  It noted F10 as fixed differently, which this report records.
- fix-affected-set, LOW, the comment on `BouncerConfig.ScopeClosed` in `internal/shedadapters/bouncer.go` still said every other call is filed as a board note: fixed (`283384361`).
- fix-affected-set, MEDIUM, `contracts/orchrole/role-run-calls.md:139` ("A scope correction ... once the task's scope is closed, it is a board note for a new task instead"): disputed, premise false.
  A scope correction changes the task's scope, and a ruling sets no scope.
  The same file's lines 36-39 keep work the run does not do, and never a change to the task, as a board note, and the rubric states that a ruling never widens the scope.
  `decision rule` therefore cannot carry a scope correction, and the board note stays the route.
- fix-affected-set, LOW, `docs/overview.md:1322` ("Once the task's scope is closed, the parent files the answer as a board note saying so instead"): disputed, premise false.
  The stop is a writer that found its board entry overtaken, which is a scope matter and no call on how the run goes on, so a ruling does not fit it.

## Disputed

No review finding is disputed.
The two self-check findings disputed above are fork findings, listed under Self-check.

## Deferred

Nothing is deferred.

## Rulings

No parent ruling reached this round.
