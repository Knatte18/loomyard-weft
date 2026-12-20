# configcli: check the board re-render on the real-hub flow's hub

`internal/configcli`'s board re-render test copied a hub of its own.
Its rows now run as one step of `TestConfigOverRealHub`, which already builds a hub and pair and checks many outcomes on them in order.
`boardrefresh_integration_test.go` is deleted.
Every rule it checked stays as a row of the new step: a write of a shown key renders the README, a write of an unshown key does not, and an autonomy override also renders the autonomy page.

## Design decisions

- The step runs after every step that wants the Bolt checkout clean, because the rendered board files stay untracked there, and before the step that writes the task's board entry, which runs last.
- The step sets `FABRIC_SKIP_GIT` and `FABRIC_SKIP_PUSH` to `1`, as the deleted test did.
  It installs the process-global beam mode reader and puts a nil reader back on its own cleanup, so no other step runs with it.
- The reconcile step that plants a profile with retired keys now restores `profiles.yaml` on cleanup.
  A profiles write checks every profile, so without the restore the new step's `profiles` write would be refused.
- The fold sheds little.
  This package started only two hub copies, both of one cached hub shape, and one `git init`; the tier0 tests use temp dirs and start no process.
  The remaining processes come from the real commits and the pair the real-hub flow needs, so no further fold cuts them.

## Figures

Tier2 on the farm, `internal/configcli`:

| | processes | git calls | top-level tests |
|---|---|---|---|
| before (baseline) | 202 | 202 | 16 |
| after (branch tip, host farm:septim) | 201 | 201 | 15 |

All 199 tests passed in the after run.

## Merge danger

**Door:** two-way
**Blast radius:** tests
