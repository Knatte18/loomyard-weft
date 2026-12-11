---
verdict: APPROVED
---

The review range is `git diff 76d2af5ab0383325aab41c3ad262b091be01735b..HEAD`: eight commits, none of them a merge.
The answer key is the decision record alone.
Its six goal points are G1 circling decision, G2 tackler records, G3 merge record, G4 step records, G5 arbiter mark and G6 shed docs.
It has no `Added after Discussion` entries and no `## Rulings`.
Each goal point has a change that builds it.
Every other hunk is forced by one of those changes: the fslink allow-list entry, the sheddriver import allow-list, the fsizekit kit, the tests, and the tackler listing skip.
The constraints document declares no PATTERN changes for this round.

## Focus verdicts

- **`ListTacklerAttempts` skip.** In scope and forced.
  `fsx.AtomicWriteBytes` creates the directory before its temp write (`internal/fsx/fsx.go:53`).
  With the atomic write alone, a failed write would leave an empty attempt directory, and the old `ReadTacklerAttempt` refused it on every pass: the goal's wedge stays.
  The spawn budget is unchanged, because `settleFresh` writes `attempt.json` before the prompt and before the spawn, so a directory without one never spawned.
  Commit `0a5027e`'s body records the skip, and `1bc0e01` carries a `Loosened-Check:` trailer.
  No PATTERN entry forbids the skip, so no `Pattern-Departure:` is needed.
  The moved assertion still pins the error for an undecodable `attempt.json`.
  The new row pins the skip at exactly two attempts and a nil error.
- **`ConsumeAttempt` rollback.** Correct on every path.
  - In-effect path: if the unchanged status write fails, the mark is removed; if it succeeds, the mark stays and `Admitted` is never called.
  - Move path: if the status write fails, the mark is removed.
  - If the move is written and the wrapped `base.Admitted` then fails, `moveWritten` is true and the mark stays.

  The rewritten doc matches the code.
- **`createCirclingDecision`.** The temp file is published with `os.Link`, and `ErrExist` maps to `ErrCirclingDecided`.
  The deferred removal deletes only the temp name.
  The temp name starts with a dot and ends in `.tmp`, so no run-directory parser matches it.
  The allow-list entry admits one `<file>:<call>` key with a reason naming the obstacle, which is the mechanism `pattern/PATTERN-lym-files.md` § Filesystem links defines.
- **`ErrMergeRecordUndecodable`.** The double `%w` lets `errors.Is` match the sentinel.
  Every other caller of `ReadMergeRecord` tests only `err != nil`, and no test matches the old message text.
  `AlignTip` now returns every read error except a decode failure.
  The new test reaches `AlignTip` (`internal/loomshed/dependencyawait.go:206`).
  Before the fix, `WriteMergeRecord`'s rename replaced the mode-0 file, so the test fails on the old code.
- **shedengine docs.** No writer of `StateCancelled` exists in shedengine; `internal/shedrun/intents.go:60` is the writer.
  The resume write fires on `st.State != StateRunning || !started` (`run.go:322`), which covers both a halt and a run at its start.
  The doc-only option of G6 is met in both docs.
- **Dropped `MkdirAll`.** Both atomic helpers create the directory themselves.
  Their temp names end in `.tmp`.
  `ListTacklerAttempts` reads only directories, and the step readers match `.inflight.json` or an exact `<id>.json`, so no scan reads a temp file as a record.
- **fsizekit and the tests.** Each test that takes the limit is a top-level test that is not parallel, and its file header names the process-global state.
  Go releases parallel top-level tests only after every sequential top-level test has returned, so none overlaps the limit.
  Each new test fails on the pre-fix code and checks what its name says.
  The `seam_enforcement_test.go` change only adds `fsx` to the allowed imports.

## Rejected

- Lens code-correctness, LOW, mark removed after `Relaunch` releases its locks (`internal/shedarbiter/consume.go`): G5's first option asks for exactly this removal.
  A concurrent consume of the same attempt fails either way, with `ErrShedBusy` while the lock is held or "already applied" in the window, and a later try succeeds, so no state goes wrong.
- Lens code-correctness, NIT, render error no longer wrapped with the path (`internal/shedadapters/circling.go`): `renderCirclingDecision` already wraps its error with the decision context, and marshalling a plain struct does not fail in practice.
- Lens code-correctness, NIT, records now created 0600: every reader runs as the same user.
  Git tracks only the execute bit.
  The package's own `writeFileAtomically` already wrote its pid and envelope files that way.
- Lens code-affected-set note, `ConsumeTacklerAttempt` carries the same mark-before-write pattern: the goal names only the arbiter, so changing it here would be unrequested scope.
