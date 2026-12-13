# planglyph: run quarry's git through gitexec and the tent freeze

`planglyph`'s delta and enclose reads run git inside quarry, which spawned it on its own.
That git ran without the hooks and config overrides `gitexec` applies, and outside tenter's freeze.
A tented agent can write its worktree's git admin dir,
so a plant such as `core.fsmonitor` there could run a program on the host.

quarry is bumped to v0.7.0, which takes an injectable git runner.
Every quarry repository `planglyph` opens now runs its git through `gitexec.Run`,
so that git takes the same overrides as other `gitexec` calls and runs frozen while a tented start is registered.
The `Bound:` line in `internal/gitexec/doc.go` that recorded the unfrozen delta read is removed.

## Design decisions

- **A git that gives no answer is not a quarry outage.**
  `gitexec` can fail a call for reasons other than git rejecting it, such as a refused freeze,
  a git below the minimum version, a git that cannot be started or one ended by a signal.
  quarry drops such an error or reports it as a verdict of its own,
  and on a per-file read it skips the file and still answers successfully.
  The per-open runner keeps the first such error,
  and `Delta` and `EncloseAt` return it, outside `ErrQuarryUnavailable`, ahead of quarry's answer.
- **A signal is read from the exit code.**
  A negative code, or one above 128 (the form under tenter's freeze verb), counts as no answer.
  git's ordinary rejections stay wrapped in `ErrQuarryUnavailable`.
- **`CheckFloor` is now unexported as `checkFloor`.**
  `Delta` no longer needs its own floor check, since the runner's error carries it.
- **quarry's git now sees the overridden config.**
  A working-tree delta in a repository that relies on a repository-scope clean filter can answer differently than before.

## To check

- quarry drops a runner failure that is not git's own rejection, or turns it into its own verdict
  (`internal/planglyph/repo.go`).
  Left to quarry, `Delta` could succeed with a file's changes missing,
  and a refused or below-minimum git could read as a quarry outage.
  `quarryGit` keeps the first such error for `Delta` and `EncloseAt`; confirm that handling covers it.
- No test reaches a freeze refusal or a frozen git through `Delta` or `EncloseAt`,
  or the above-128 exit code of a signal-ended git.
  The seam that enables the freeze under `go test` is in `gitexec`'s `export_test.go`,
  out of reach of `planglyph`'s tests.

## Merge danger

**Door:** two-way
**Blast radius:** planglyph
