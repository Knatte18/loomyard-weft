```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check the fix set's consistency with its siblings through the fix-code-consistency lens.

**Findings**

1. LOW. Changed text: `internal/dobbyengine/triage.go:378` (`sweepStep`) and the `Line.OperatorText` doc at `internal/autonomyengine/handover.go:46-47`.
   - The F3 fix sets `OperatorText` only for the triage line at `triage.go:575`.
   - `sweepStep` still hands `moduleLine(autonomyengine.LineSweep, ...)` with no `OperatorText`. `sweepLine` asks the orch to bundle into darn or motif tasks and release them, so a `worktree-level` refusal on a sweep line quotes that ask under the operator verdict, as the triage line did before the fix.
   - The new doc says "A triage or sweep line put to the operator for a refusal quotes it". Sweep lines never carry the field, so the doc and `handTriage`'s doc at `handover.go:140-142` claim more than the code does.
   - Either set it for sweep lines, or narrow the docs to triage lines.

2. LOW. Changed text: F8's fix to `contracts/stencils/beam/beam-template-intake.md:1`. Its twins were left as they were.
   - `contracts/stencils/beam/beam-template-triage-agent.md:1` says it is "the cold session a worktree's dobby starts where the settlement table's note-to-task row gives the autonomy module th…". The module starts the triage agent now, as F5 says for `doc.go`.
   - `contracts/stencils/stencils.go:807` says "the cold session a worktree's dobby starts for one `[dobby triage]` line or sweep line".
   - Both are the same stale claim F8 and F5 fixed for the intake prompt and the beamcli doc.

**Findings whose set I left unchecked**
- F2: it is a decision-class finding, so it is out of the fix set.
- F4: I searched role and stencil texts for the "one report" wording and found no other instance. I did not check the other `contracts/orchrole` files for module-mail mentions, so D11's "role files" set is not fully covered.
- F7: all uses of `c.Tidy` are in `tidy.go`, and none is stale. I did not look at tests outside the flow test that read the cache's `Tidy`.

**Calls made**
- One combined `grep` batch in `autonomy-board-module`, covering four sets: dobby-starts wording in docs and stencils, `c.Tidy` consumers, `OperatorText` and `moduleLine` callers, and triage-agent start wording. My context lacked these repo-wide searches.

I created no throwaway repositories.
