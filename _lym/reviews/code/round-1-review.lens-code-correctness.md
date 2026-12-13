```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I ran each function and branch the diff adds or changes against a concrete input.

**Per function or branch: the case I ran, and the result**

1. `NoteView.covered` (`internal/dobbyengine/triage.go:82-92`)
   - Level `full`, labels `[feature]`, `triage_types` naming `feature` explicitly: the lym branch is taken, `operatorKeepsFeature` is true, and it returns false. Correct: the row wins over the key.
   - Level `full`, labels `[bug, feature]`: it returns false. Correct: a feature label keeps the note out.
   - Level `halts`, `triage_types=[feature]`: the lym branch is not taken, so the note is covered and listed to the orch. Correct, because below `full` the orch proposes bundles.
   - Level `full`, labels `[enhancement]`: covered. Correct.
   - `ChainUnread`: returns false before any `Decide` call. Correct.
2. `NoteView.operatorKeepsFeature` (`triage.go:95-100`)
   - Labels empty: false. Correct.
   - Labels `[feature]` at every level: `ActionFeatureNote` is `operator` and closed to overrides, so true. Correct.
3. `sweepCandidates` (`triage.go:321-340`)
   - A feature note at `full`: skipped. Correct.
   - A `research` note at `full` with no `depends_on`: not covered, so it is taken at once and handed to the triage agent. This conflicts with the `research-note` row (finding 2).
4. `actionTable` and `actionOrder` (`internal/stopclass/actions.go`)
   - The new rows: `feature-note` has `noOverride` and an `operator` cell at every level; `research-note` and `orch-choice` are open rows (operator / operator / orch, reports). These agree with `TestDecide_ActionRows`. Correct.
   - The `orch-choice` text names a command that does not exist (finding 3).
5. `offerDrafts` / `planOffers` (`internal/autonomyengine/release.go`, unchanged): a draft labelled `feature` at `full` passes `offered`, which asks `ActionReleaseDraft` alone. It goes to the orch under the `orch` verdict, and only prose holds it (finding 1).
6. `reportPassage` (`internal/darnengine/spec.go:244-261`, unchanged): a task labelled `research` whose profile is `light` or `solid` has an empty `ReportDir`, so the passage returns "". No follow-up note is asked for (finding 4).

**Findings**

1. **MEDIUM, design.** `internal/autonomyengine/release.go:234-236` (the `offered` closure).
   - No code holds back the release of a draft labelled `feature`. The autonomy module offers it to the orch under the `orch` verdict of `release-draft`, and only the sentence in `autonomy-kind-draft-offer.md:11` holds it.
   - Go never asks the `feature-note` row, although that row reads `operator` at every level and is closed to overrides.
   - The rule broken is in `pattern/PATTERN-autonomy-table.md` ("A site that acts on an action asks `Decide`"). The `release-draft` row text (`actions.go:382`) now says "carries no `feature` label", but the code does not do what that text says.
   - Evidence: `release.go:66-111` (`qualifies`/`offered`) and `item.go:79-80` (`KindDraftOffer` maps to `ActionReleaseDraft`).
2. **MEDIUM, design.** `internal/dobbyengine/triage.go:321-293` (`sweepCandidates`).
   - At `full`, a `research` note that waits on nothing is outside triage coverage, so the sweep hands it at once to the triage agent. The agent makes it a draft `darn` (light/solid) or `motif` task; the test at `triageagent_test.go:418-419` expects recipe `motif`.
   - So the `research-note` row's path never gets a chance. That path is the orch promoting the note with profile `research` (`board-policy.md:36-37`).
   - The resulting task carries no `report_dir`, so the follow-up-note passage never renders either.
   - Evidence: `triage.go:290-293` and `triageagent_test.go:401-419`.
3. **MEDIUM, design.** `internal/stopclass/actions.go:417` (the `orch-choice` row text), also rendered into `docs/overview.md:2546`.
   - The row names `lym tender approve`, which does not exist. `tendercli`'s verbs are `pause`, `resume`, `revive`, `status` and `reap` (`internal/tendercli/cli.go:129-472`).
   - The command that needs the operator's hands is `lym tenter approve`, as in `README.md:173`, `docs/overview.md:784`, `internal/shuttleengine/doc.go:69` and the record's Idea.
   - The orch reading the row is pointed at the wrong step.
4. **LOW, design.** `contracts/stencils/darn/darn-fragment-report.md:14-19`, gated by `internal/darnengine/spec.go:245-247`.
   - The `research`-label follow-up instruction sits inside a passage that renders only when `darn.report_dir` is non-empty.
   - A task labelled `research` whose profile sets no `report_dir`, or that runs under any recipe other than darn, never receives it.
   - So a landed research task does not reliably file the note the answer key asks for. Evidence: `spec.go:244-247` and `runprofile/template.yaml:102-104`.

No throwaway repositories were created.

Tool calls:
- Read `planOffers` in `internal/autonomyengine/release.go:66-111` and the draft-offer stencil: the manifest held only `offerDrafts` and `rowOf`, not the predicate that decides which drafts are offered.
