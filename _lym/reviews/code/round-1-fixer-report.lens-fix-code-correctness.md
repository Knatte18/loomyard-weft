```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check of the code changed by the review fixes (F1's `offered` closure, F3's `orchPromotesResearch` skip, the two test edits, the `LabelResearch` move).

I found no `BLOCKING` or `MEDIUM` findings. Walked through by input:
- **`offered`:** a feature draft task at full is held, and so is a project with such a member. A feature-labelled project with bug members is still offered. A failed level read holds everything, and an unknown slug yields a zero entry that falls through to `release-draft`.
- **Sweep skip:** a research note at full is left out. Both changed tests failed with their code broken and pass restored.

1. **LOW**, `internal/dobbyengine/triage.go` `orchPromotesResearch` / `sweepCandidates`: F3 closes only the sweep route to the triage agent.
   - `covered()` (`triage.go:81-93`) has no research exclusion. Where a place's `triage_types` names `research` (the default is `"bug"`, `template.yaml:31`), a research note still goes out on a `[dobby triage]` line.
   - At full that line starts a triage agent, which drafts the note without profile `research`, so it files no follow-up note.
   - This needs a non-default setting, and the review's fix asked only for the sweep.

2. **LOW**, `triage.go:104-108` and the new text in `docs/overview.md` and `internal/dobbyengine/doc.go` ("a `research` note the `research-note` row gives the orch"): the skip reads the row without cell overrides.
   - It passes `stopclass.Reading{Level: note.Level, Read: true}` with no `Overrides`, and `research-note` is not `noOverride` (`actions.go:358-362`).
   - With `research-note` overridden to `operator` at full, the sweep still skips the note although the row no longer gives it to the orch.
   - The effect is mild, since the orch then proposes the note to the operator. Other triage decisions, such as `lymActs`, ignore overrides in the same way.

Tool calls (no throwaway repositories created):
- grep of `Reading`, the `research-note` row, the row's call sites and the dobby note level: my context did not show `Reading`'s fields or that row.
- grep of overrides in `dobbyengine` and `beamcli`: my context did not show whether triage reads cell overrides.
