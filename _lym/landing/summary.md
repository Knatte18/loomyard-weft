# Run quarry's git through gitexec

`planglyph` reads glyph deltas and enclosing symbols through quarry's `DeltaGit` and `EncloseAt`.
Until now quarry ran those reads with its own `exec.Command("git", ...)`.
That git skipped every protection `gitexec` gives a git child:
lym's own hooks directory, the override of each program-running config key a repository scope sets, and tenter's freeze while a tented start is registered.
A tented program can write its worktree's git admin directory, so a key it planted there, such as `core.fsmonitor`, ran on the host the next time a delta was read.
`internal/gitexec/doc.go` named this as a Bound.

## Change

- quarry goes from v0.6.0 to v0.7.0, which lets a caller pass a git runner to `quarry.Open`.
- `planglyph.openRepo`, the one `quarry.Open` call in the repository, passes `runQuarryGit`.
  That runner calls `gitexec.Run` in the repository root, so every git call quarry makes takes the overrides and the freeze.
- `Delta` still checks git's version floor itself before `DeltaGit`.
  When the runner fails quarry's repository check, quarry reports the repository as not a repository and drops the runner's error.
  Without the explicit check, a git below the floor would read as a quarry outage.
- The Bound line in `internal/gitexec/doc.go` is gone.
  The `CheckFloor` sentence there now describes the caller it still serves.
  The `planglyph` package doc and its entry in `docs/overview.md` say that quarry's git runs through `gitexec`.

## Tests

`TestRealGitDelta` gains a step that plants a `core.fsmonitor` script and a clean filter in a fixture repository's own config.
It then reads a working-tree delta and checks that neither program ran.
With quarry's default runner the step fails, with `["clean" "fsmonitor"]` reported as run.
With the `gitexec` runner neither runs.

## Merge danger

**Door:** two-way
**Blast radius:** planglyph
