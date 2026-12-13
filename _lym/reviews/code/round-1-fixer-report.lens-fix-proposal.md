```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that the fix carried out (F2 to F7, plus the as-proposed parts of F1 and F3).

**Findings**

1. `LOW`: `internal/dobbyengine/triage.go` `orchPromotesResearch`, and the skip statements in `docs/overview.md` and `internal/dobbyengine/doc.go` (F3).
   The skip decides from `stopclass.Reading{Level, Read: true}`, which carries no `Overrides`.
   `research-note` is an overridable row (`actions.go:358-362`, no `noOverride`).
   With `research-note` overridden to `operator` at `full`, the sweep still skips the note, although the docs say it skips only a note "the `research-note` row gives the orch".
   The orch, which does read overrides, then only proposes it to the operator.
   The sibling `operatorKeepsFeature` is safe because `feature-note` takes no override.

2. `LOW`: the same skip (F3) closes only the sweep path.
   `covered()` still covers a research note when `beam.triage_types` names `research`.
   At `full`, `postTriage` then lists it on a triage line, and the triage agent can draft it as a darn or motif task.
   That is the defect F3 described: the note never goes through profile `research`, so it files no follow-up.
   The default is `triage_types: "bug"`, so only a configured hub hits this.

3. `LOW`: `contracts/orchrole/orch-role.md`, the go-ahead working rule (F7).
   The list now names `release-draft`, `task-from-note` and `feature-note`, but not `research-note`.
   That row also leaves a promotion and release to the operator at `off` and `halts`.
   The phrase "or any other step that starts work" still covers it in substance.

I built no breaking case for F2, F4, F5 or F6, or for F1's kept stencil sentence.

**Tool calls**

- One `grep` over `stopclass`, `dobbyengine`, `beamcli/dobbytriage.go`, the beam stencils and `role-triage.md`: my context lacked the `Reading` struct, the `research-note` row definition, how the dobby builds a note's level, and whether the triage prompts mention research (no match).

I created no throwaway repository.
