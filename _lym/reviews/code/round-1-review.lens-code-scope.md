```yaml
lens: code-scope
outcome: reported
```

Task: trace the diff's changes to the decisions that ask for them (lens code-scope).

**Decisions** (the decision record alone is the answer key; it has no `Added after Discussion` entries and no rulings)
- G1: `insert-card` and `remove-card` must not produce edits that `validate-plan` refuses as `done-card-edited` or `overview-frame-edited`.
- G2: the fix takes one of three alternatives:
  - (a) the verbs leave protected references untouched;
  - (b) `validate-plan` accepts the renumbering;
  - (c) the verbs refuse a mid-plan insert.

**Changes to decisions**

| # | Change | Traces to |
|---|---|---|
| 1 | `internal/runplan/begun.go`: `FrozenPlanFiles`, with `doneCardIDs` extracted from `DoneCards` | G1, G2(a). The extraction is forced, so both readers share one reading of "done". |
| 2 | `internal/planparser/renumber.go`: `frozen` parameter on `InsertCard` and `RemoveCard`, `keepFrozenLines`, `cardIndexSpan` | G1, G2(a), for both verbs |
| 3 | `internal/loomcli/renumber.go`: `runCardVerb` passes `FrozenPlanFiles(st)` to both verbs | G1, G2(a) |
| 4 | `FrozenMentions` and the envelope key `frozen_mentions`, with `sortMentions` and `mentionEntries` | Forced by change 2. The help text tells the agent to fix `prose_mentions` by hand, so a frozen line listed there would bring the refused edit back. Dropping the line would hide a stale reference. |
| 5 | Both verbs' `--help`, the `doc.go` of loomcli and planparser, `loom-plan-spec.md`, `docs/overview.md` | Forced: they describe the changed behaviour |
| 6 | Doc comments split into shorter sentences on `RenumberResult`, `InsertCard`, `RemoveCard` and `renumberEdit` | Forced: each comment gains text for change 2 or 4 |
| 7 | New and extended tests in `begun_test.go` and both `renumber_test.go` files, with the signature updates | Forced by changes 1 to 4 |

**Decisions to changes**
- G1: built by changes 1, 2 and 3.
- G2: alternative (a) is built by changes 1 to 3, the same way for insert and remove. Alternatives (b) and (c) have no change, and need none because the entry offers them as alternatives.

**Findings:** none. No change is without a decision, and no decision is unbuilt.

**Considered and not raised**
- With no recorded overview frame and no baseline copy, `validate-plan` still refuses the Card Index change the verbs must make (`internal/loomshed/gates.go`, `unframedOverviewFindings`). The entry covers only edits outside the Card Index. `loom-rubric-plan-review.md` already says that case needs a fresh run.
- The production callers of `InsertCard` and `RemoveCard` are the two verbs in `internal/loomcli/renumber.go`; no other caller was missed.

**Tool calls**
1. A grep of `internal` for Go code reading the overview's "Applies to" card references. My context did not show whether another validator check reads those stale references. It found none.
