```yaml
lens: fix-way-forward
outcome: reported
```

fix-way-forward lens: checked that each step, row and flow the fix introduced can be carried out from the state it names.

Findings:

- **LOW**: the `stencilpins` step has no position in `TestLoomVerbsOverABadReedPair` (decision-record D4, `internal/loomcli`, `tier1` bullet, the `stencilpins` sub-bullet, "drops the run's status file and enters through `lym loom step`, whose bootstrap seeds and writes the pins before reed Up refuses"). The bootstrap reaches the pin write only in a state whose seed it accepts.
  - Several of the flow's steps leave an arras seed with no stored record, for example "a first start of an arras entry with no stored record is refused".
  - In that state the bootstrap refuses at `refuseMissingStoredRecord`, before the seed and the pin write (`internal/loomcli/sharedbootstrap.go:140-142`, then `Seed` and `writeStencilPins` at `:149-176`).
  - The heal step does get a named position, "right after the step that refuses with the bootstrap kind at reed Up". The stencilpins step needs one the same way, after a step that leaves a tapestry seed or a stored record.

Checked and holding:

- **Heal step position:** the step that refuses with the bootstrap kind at reed Up shows the bootstrap passes in that state. Bootstrap step 3 commits on every invocation (`sharedbootstrap.go`, the step 3 comment), so the heal step's `lym loom step` reaches the origin commit.
- **Stencil edit survives between the two `lym loom step` calls:** the hub reconcile writes no stencils (no stencil reference in `internal/hubreconcile` or `internal/configsync`). The second seed therefore sees the edited stencil, and the step's pin assertion can fail.
- **Helpers exist:** `seedStencilCopies` (`internal/loomcli/hubfixture_helper_test.go:132`) and `recordsPathspecStatus` (`internal/loomcli/smoke_helpers_test.go`) are both in the package.
- **burlerengine run-error row is reachable:** the engine flow can drive a run error through the caller's `errors.Is` classification. Today's `halfScript{startErr: ...}` rows drive `Fix` through `fakeShuttle` (`internal/burlerengine/fix_test.go:314-315`).
- **`resumerefusal` resume step:** it keeps today's setup (`seedGoDriverRun`, `seedAndCommitStatus`) and its stamp and reed-state assertions, so it runs as it does today.

Throwaway repositories created: none.

Tool calls:
- grep over `internal/hubreconcile` and `internal/configsync` for stencil writes, and over `internal/loomcli` tests for `hubStampPath`: my context did not show whether a verb's hub reconcile rewrites the hub's stencils directory.
