# gate: name reused runs; never reuse billed, manual or opted-out runs

A run often gates the same tree twice, such as a review fix's gate followed by the landing gate,
or a batch gate followed by the plan-level verify.
`lym gate test` already skips such a tier through its green record (`internal/gatecli/green.go`).
That record is keyed by the clean worktree's tree, the tier's fingerprint, the module and the args.
This change closes gaps in what a reused tier reports and in which tiers may be reused.

## What changes

- **A reused tier names the runs it reuses.**
  Each green entry keeps the log paths of the runs whose passes it stands on (`runs` in `green.json`).
  The run record of a tier carried whole or in part lists them as `reused_from`.
  For a tier carried whole, a stderr line before its summary line names them too.
  An entry written before this change names no run, and the line says so while no later pass has joined it.
- **The billed tier and manual tiers are never reused.**
  `gateslot.BilledTier` and a tier marked `manual` run only when a call names them, so a call that names one wants it run.
  Their passes are still recorded, so one can serve as the base of a computed scope.
- **A gate key can opt out.**
  `gate.gates.<key>.reuse: false` keeps the key's call from carrying any tier, the inert-history carry included.
  The call still records its passes for later calls, and keeps its scope.
  Unlike `--no-carry` and a tier's `carry: false`, it does not widen a tier to a whole run.
- **`lym gate report` counts partly reused tiers apart.**
  A tier that ran only what no earlier pass covered counts in a new `partly_carried` field, not in `tier_runs`.
  Tiers reused whole already counted in `carried`.

## Design decisions

- The green record stays in the worktree's never-tracked gate directory, so no pass crosses machines or worktrees.
  The repeated gates this targets run in the same worktree.
- Reuse needs the same tree hash, with one existing exception:
  under `gate.inert_paths`, an ancestor's whole pass still carries over an inert-only diff.
  The entry written for the new tree keeps the ancestor's runs.
- Runs are tracked per entry, not per package.
  A joined package entry holds the runs of the passes joined into it,
  so a reuse of some of its packages can name a run that passed none of those.
  A new pass joined onto an entry written before this change leaves only the new run named,
  so a reuse of the older packages names the wrong run.
- A dirty worktree, an untracked non-ignored file, and a failed or abandoned run already prevented reuse.
  So did a change to what the tier's fingerprint covers (`tierFingerprint`), `gate.inert_paths` included;
  it leaves out `parallel`, `slots` and the timeouts, and covers the build step only for a `shared_build` tier.

## To check

- **Ignored files do not block reuse** (`openGreen` in `internal/gatecli/green.go`).
  The clean check is `git status --porcelain`, which omits ignored files,
  so a changed ignored file that a test reads does not stop a tier from being skipped,
  and the skipped tier can hide a failure.
- **The inert-history carry reuses a pass from another tree** (`carriesOverInert` in `internal/gatecli/green.go`).
  With `gate.inert_paths` set, the landing gate after its merge and the landing batch gate
  can reuse an ancestor's pass instead of requiring an exact tree match. The key is empty by default.
- **Every skip path names its runs** (`subtract` in `internal/gatecli/green.go`).
  This includes a tier or guard step skipped through package entries,
  which names the runs of the entries that passed a skipped package.
- **Config key name in comments** (`internal/gatecli/green.go`).
  Check that the `greenRun.noReuse` and `openGreen` comments name the key in full, as `gate.gates.<key>.reuse`.
- **A blocked partly reused tier is not counted apart** (`reportBlocked` in `internal/gatecli/build.go`).
  When a failed build blocks it, its record carries no `reused_from`, so it counts in `tier_runs`.
- **The run an inert carry names** (`internal/gatecli/scopes_integration_test.go`).
  The inert-carry case also checks the record's `reused_from` and the new entry's runs.
- No test covers a run whose record could not be written, which is meant to be stored as naming no log.

## Merge danger

**Door:** two-way
**Blast radius:** gate
