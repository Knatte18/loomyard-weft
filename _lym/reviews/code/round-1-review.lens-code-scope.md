```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I mapped each change in the diff to the decision record's `## Goal` points and found no scope findings.

**Decisions.** The answer key is the decision record alone. Its `## Change` list has three points, and the record has no `Added after Discussion` entries:
- G1: bump quarry to v0.7.0.
- G2: open every quarry repository lym opens with a runner backed by `gitexec`.
- G3: drop the Bound line in `internal/gitexec/doc.go`.

**Changes and what they trace to:**
- C1 `go.mod` and `go.sum` move quarry from v0.6.0 to v0.7.0. This builds G1.
- C2 `internal/planglyph/repo.go`: `openRepo` now calls `quarry.Open(worktreeRoot, quarry.WithGitRunner(runQuarryGit))`, and `runQuarryGit` is added over `gitexec.Run`. This builds G2.
  - `openRepo` is the only `quarry.Open` call outside tests (grep in the manifest).
  - `quarrycli`, `loomshed`, `batcher`, `failuretrace` and `planparser` import quarry for its types only, or go through planglyph.
  - So every repository lym opens is covered.
- C3 `internal/gitexec/doc.go` drops the line `Bound: a git spawned outside this package, such as quarry's delta read, runs unfrozen.` This builds G3.
- C4 `internal/gitexec/doc.go` rewords the `CheckFloor` sentence. Forced by C2: the old wording described a git spawn outside the exec core, which C2 removes.
- C5 `internal/planglyph/delta.go` rewords Delta's doc comment (runner spawn, why the floor check stays). Forced by C2: the old comment said quarry runs `exec.Command` itself and that the spawn never reaches the exec core.
- C6 `internal/planglyph/doc.go` and `docs/overview.md` each add lines saying quarry's git runs through `gitexec`. Forced by C2: these are the docs for the behaviour it changes, landing in the same diff.
- C7 `internal/planglyph/delta_integration_test.go` adds the planted-programs subtest to `TestRealGitDelta`. Forced by C2: it tests the new runner wiring.

**Decisions and the changes that build them:**
- G1: C1.
- G2: C2, with C4–C7 forced by it.
- G3: C3.

No change lacks a decision, no decision lacks a change, and the commit carries no `Pattern-Departure:` trailer that needed judging.

Findings: none.

Tool calls: none. Everything came from the inherited context: the diff pieces, the decision record, `git log` over the range, and the grep for `quarry.Open`, `openRepo` and quarry imports.

No throwaway repositories were created.
