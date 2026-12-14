```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens, challenging the reviewer proposals the fix carried out (F1, F2, F4, F6, and the proposal parts of F3 and F5).

1. **LOW.** Changed text: `internal/loomcli/ruling.go`, the new `notifyLiveRuns(deps, halted, ...)` call in `decisionRuleVerb` (F4, as proposed).
   - **Summary:** on a halted run, the `notice_held_back` reasons tell the parent something untrue about a ruling.
   - **Evidence:** `heldBackReason` (`decision.go:561-574`) says of a Webster Master session that "the fresh session the run's re-entry starts carries the decision". It says of a Weaver strand that "the run's re-entry sends the strand the entries it lacks".
   - A ruling is not an added entry. A grep for `RulingLines`, `RecordedRulings` and `## Rulings` in `internal/websterengine`, `internal/weaverengine`, `internal/loomshed` and the webster and weaver stencils finds nothing, so neither re-entry path delivers it.
   - The case needs a left-over Webster or Weaver strand on a halted run whose scope is closed, so it is narrow.

2. **MEDIUM.** Changed text: the in-scope bullet in `contracts/stencils/burler/burler-step-review.md` (F2 with F3's premise clause) against the closing paragraph of `priorFindingsBlock` in `internal/burlerengine/prompt.go`.
   - **Summary:** the two rules in the same prompt set opposite defaults for a ruling whose premise cannot be checked.
   - **Evidence:** the stencil narrows only for "a ruling that bears on the finding, and whose premise the code bears out". The Go text narrows unless "the code shows the premise false".
   - A ruling such as "leave the origin read unbuilt" or "accept the gap" states no premise the code can bear out. Under the stencil it does not narrow, and under the block it does.
   - Wording the stencil as "unless the code shows its premise false" would match.

Nothing found against F1's held-finding scoping or F6's drop of the ID field.

Tool calls: one grep of the webster and weaver packages and stencils for ruling readers, which my context did not cover.
