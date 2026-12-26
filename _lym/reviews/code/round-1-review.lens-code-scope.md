```yaml
lens: code-scope
outcome: reported
```

Task: trace every change in the diff to the goal points of the decision record (code-scope lens).

**Decisions.** The record's `## Decisions` is empty and it has no `Added after Discussion` entries, so these are its `## Goal` points:

- G0: a goal project starts with a `motif` run on `motif.discussion.interactive`.
- G1: it reads the whole dossier before the first question and builds on it in place of its own study.
- G2: it asks what the operator pictures: look, feel, examples, disappointments.
- G3: the record holds must/should checks and a budget in the defined form.
- G4a: the operator approves the record, not the review.
- G4b: the review still runs first, and what it finds unclear goes to the operator in the same pane.
- G5: on approval, the goal, checks, budget and approval are written to the project.
- G6: the entry becomes a Sketch and `raddle` splits it, as today.
- G7: every other `motif` run works as today.

**Per change**

| # | Change | Traces to |
|---|---|---|
| C1 | `motif.discussion.goal_interview` key, `DiscussionConfig` field, seam (`motif.yaml`, `config.go`, `keys.go`, `motif.go`, `goalinterview.go`) | G0, G7 (limits the additions to the interview) |
| C2 | Goal interview directive, its renderer and the `goal_directive` marker | G1, G2, G3 |
| C3 | `goal-form` findings in the discussion check, `ParseGoalBudget`, spec sections `## Checks` and `## Budget` | G3 |
| C4 | `operator_settles_setting` on the Bouncer, `acceptForOperator`, no board store at the review | G4a, G4b |
| C5 | Goal-Approval row: producer, recipe entry, seat table, stencil, preparation | G4a, G4b |
| C6 | `goal-propose`, `goal-approve`, `ReadNewestTurn` | G4a |
| C7 | `ApproveInterviewedGoal` | G5 |
| C8 | Store of the record on the entry after Goal-Approval | G6 |
| C9 | `OwnsDecisionRecord` and its use in `decision add`/`replace` and the runs view; `PastDiscussionApproval`; interrupt policy; timing phase | Forced by C5 |
| C10 | `rowverbs.go` extraction and the `raddleverbs.go` rewrite onto it | Forced by C6 (shared helpers; the raddle refusal's parts are passed through) |
| C11 | Escalation code moved to `bouncerescalate.go`; `commitDiscussion`, `discussionCommitPathspec`, `sessionReaderOf` and `discussionCheck` moved or extracted; lower file-length ratchets | Forced by C4 to C6 (the ratcheted files may not grow) |
| C12 | `envkit`, `battencli`, `shuttleparity`, recipe and stage-number tests | Forced by C1 and C5 |
| C13 | `docs/overview.md`, board and shed specs, `role-run-calls.md`, PATTERN edits, package docs, `loom-fragment-design-write-limits.md` banner | Forced by C1 to C7 |

No change traces to nothing, so I found no unrequested scope.

**Per decision:** G0: C1. G1: C2. G2: C2. G3: C2, C3. G4a: C4, C5, C6. G4b: C4, C5, in part (findings 1 to 3). G5: C7. G6: C8, with the split itself unchanged. G7: C1 and the row's entry gate. No decision is without a change.

**Findings**

1. **MEDIUM, `scope`: `review_ask_parent` still sends unclear points to the parent in a goal interview.**
   - Location: `internal/shedadapters/bouncerescalate.go`, `acceptForOperator`; `contracts/specs/shed-recipe-spec.md`, the `operator_settles_setting` paragraph (about line 136).
   - G4b sends what the review finds unclear to the operator, and the spec says "no round of the segment awaits the run's parent". The new setting is honoured only in the escalation path. With `review_ask_parent` true (default false), a Discussion-Review round still asks the parent and waits.
   - Evidence: the spec text is in the diff I read. The `review_ask_parent` path is from the handler's earlier reading; I did not re-read it and have no line number.

2. **MEDIUM, `scope`: some unclear findings never reach the operator.**
   - Location: `internal/shedadapters/bouncercarryover.go`; `contracts/stencils/loom/loom-template-goal-approval.md`, Step 2.
   - The Goal-Approval session learns the review's findings from the `lym:carry-over` blocks. The carry-over drops LOW and NIT entries unless their class is `decision`. A `design` finding below MEDIUM that the fixer hands to the parent triggers the escalation, is accepted for the operator, and then appears in no block.
   - Evidence: the stencil's Step 2, read here. The carry-over filter is from the handler's earlier reading, noted there as unconfirmed, so check it before keeping this finding.

3. **LOW, `scope`: the unclear points go to a new session, not the interview's own.**
   - Location: `contracts/recipes/motif-recipe.yaml`, the Goal-Approval row's comment (about line 143).
   - G4b says "in the same pane". The row starts "one interactive session in the run's window", and its stencil opens with "You take over from the interview". The new agent knows the interview only through the record and the support log. Nothing records this as a chosen departure.
   - I did not check whether the new session reuses the interview's tmux pane. If it does, only the change of session remains and this can be dropped.

**Tool calls (6)**

1. Diff stat, decision record and commit messages: the summarized context lacked the record's exact text and the commit bodies. The stat part failed on a pathspec error.
2. Production code diff: failed on the same pathspec error and returned nothing.
3. Documentation, stencil and recipe diff: failed on the same pathspec error and returned nothing.
4. Diff stat with the documentation, stencil and recipe diff: my context held only a summary of these hunks. Output was cut at the size limit, inside the `motif.yaml` hunk.
5. Outline of the production Go hunks: needed to group hunks into changes, which the summary did not list. Output was cut at the size limit, inside `bouncerescalate.go`.
6. Small supporting hunks (`envkit`, `shuttleparity`, `battencli`, `raddleverbs.go`, `decision.go`, config and others): the summary did not give their purpose. Output was cut at the size limit, inside `envkit_test.go`.

I did not see the PATTERN and `viewcli/runs.go` hunks here; C9 and C13 place them from the summary and the diff stat. I created no throwaway repository and changed no file.
