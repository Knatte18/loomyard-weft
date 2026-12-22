```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, tracing the diff's changes to the Goal's points.

**Decisions** (the record is the only answer key, and it has no `Added after Discussion` entries)
- G1: at Describe, `decision rule` refuses and names a new task on the board as the way forward; the row decides.
- G2: a call that asks for no change gets a way through, such as a flag, and is recorded without a notice to Describe or Describe-Review.
- G3: the refusal does not reach PR-Review.
- G4: the orch's instructions on rulings say the same in one place.

**Changes to decisions**

| Change | Traces to |
|---|---|
| `JudgeRulingRow`, `RulingRow` and `decisionWayRuleAtDescribe` (`internal/loomcore/rulingrow.go`) | G1, G2, G3; placed in the core as PATTERN-loom-core requires |
| Row check and refusal in `decisionRuleVerb` (`ruling.go:146-149`) | G1 |
| `noChange` field and `--no-change` flag | G2 |
| Notice skipped when `row.Notify` is false (`ruling.go:173-184`) | G2 |
| Notice-length check skipped with it (`ruling.go:161`) | Forced by the skipped notice |
| New bullet in `loom-run-calls-spec.md` | G4, and states G1 to G3 |
| `rule` help text, `doc.go`, `docs/overview.md`, file and function comments | Forced by G1 and G2 |
| `TestJudgeRulingRow`, new rows and fields in `TestDecisionRuleVerb` | Forced by G1 to G3 |

No change traces to nothing.

**Decisions to changes**
- G1: built for the recipes with a Code-Review segment (arras, darn, sampler). Not built for hardener; see finding 1.
- G2: built. The diff silences every live agent at Describe, where the Goal names only Describe and Describe-Review. The change description states this, and I do not count it as unrequested scope, since the ruling asks no agent to act.
- G3: built. Any row other than Describe returns `Notify: true`.
- G4: built. The rule stands in the run-calls spec, and `role-run-calls.md` already sends the orch to `lym loom call-rules`. No orchrole edit is needed, although the entry's `touches` lists `contracts/orchrole`; PATTERN-one-job-text rules out a second copy.

**Findings**

1. **MEDIUM, class `scope`**, `internal/loomcli/ruling.go:143`
   - Summary: at the hardener recipe's Describe row, the refusal does not name a new task. It sends the caller to `lym loom decision add`, "which the run's agents act on as a decision".
   - Evidence:
     - `contracts/recipes/hardener-recipe.yaml:167` has a Describe row, and that recipe's only review segment is `Harden-Review` (lines 52, 83, 123).
     - `scopeClosedAt` in `internal/loomcli/decision.go:292` therefore answers false: `CodeReviewRunSubdir` finds no `Code-Review` Bouncer row (`internal/loomrecipe/scopeline.go:48-60`).
     - `ruling.go:143-145` then refuses with `decisionWayRuleOpenScope` (`ruling.go:41`) before `JudgeRulingRow` runs at line 146.
   - Effect: G1 sets the rule by row, with no exception by recipe. The caller is steered to a verb that would tell the Describe agents to act on a change they cannot make, which is the defect the entry reports. `--no-change` has no effect there either.
   - Fix: judge the row before the open-scope refusal, so Describe gives the same answer in every recipe. Cover it with a row in `TestDecisionRuleVerb` that sets `row: "Describe"` and `openScope: true`.

Tool calls: none.
