```yaml
lens: way-forward
outcome: reported
```

Way-forward lens: I checked each refusal, stop and recovery step the cards add and whether the next step it names can succeed from the state it leaves.

**Findings**

1. **MEDIUM — Card 3 (`3-drift-step-rules`), D2's no-change bound.** The card claims an unreadable parent "gives no names and so the `.1` candidate; the rename `backUpBaseline` then makes fails as it failed before". Both halves are false.
   - Evidence, `internal/driftengine/capture.go:262-276`: `nextFreeBackup` calls `os.Lstat` on each candidate. That needs only search permission on the parent, never read permission. `backUpBaseline` has already read `baselineDir` (`capture.go:230`), so the parent is searchable.
   - A parent that is searchable but not readable works today. Under the card, `os.ReadDir` fails, no names come back, and `.1` is taken even when `.1` or `.1.meta` exists.
     - If an empty `.1` directory exists, the rename replaces it.
     - If `.1.meta` already exists, the meta rename fails and the backup rolls back, so the capture fails where it succeeds today.
   - Fix: keep existence as the fact the caller fills. Either have `backupFacts` carry an exists answer per candidate, filled from `os.Lstat` as today, or return the `ReadDir` error from `nextFreeBackup` so `backUpBaseline` refuses with it. Drop the "fails as it failed before" sentence either way.

2. **LOW — Card 1 (`1-cmd-wiring-table`), the arbiter's deletion entry, point 2.** Step 1 runs the redundancy command but names nothing to do when the command fails or is refused.
   - Cards 7, 21, 26 and 34 each say "a failed or refused command is named in the card's report, and the card then deletes by D5's criteria alone"; card 1 has no such line.
   - The session's guard refuses some raw go runs, so the refusal can happen. As written, the card stops at step 1 with no next step.
   - Fix: add the same fallback line. Here it means deleting only the wiring fold set by D6.

3. **LOW — Card 34 (`34-beam-cut`), step 7, D7's after figures.** The step says "a failing call is fixed … and run again", but names no next step for the answer the call actually gives first.
   - The command `lym gate test --tier 1 --no-carry --host local …` carries no `--wait`. From an agent strand it runs detached and answers `done: false` (exit 75) once its keep-warm cap passes.
   - The figures can only be read after a passing call whose `latest.measured` falls at or after the start. The card should say to repeat the same command in a turn that does nothing else until it answers done, or add `--wait`, as the before call did (see the overview's D7 bullet).

**Per refusal or recovery step**
- **Progress:**
  - cards 7, 21, 26 and 34: a failed or refused redundancy run is named, then deletion goes by D5
  - card 16: no redundancy run, deletion by D5
  - card 9: a pending update refusal with `blocked`, closed once it ends
  - card 9: a kept-off end, then `closeOnceKeptOffEnds`
  - card 10: a kept-off Provision refusal keeps the `keptOffRefused` mark, so the card 9 close follows
  - card 11: busy after a trim, with the own-user or farm-user way forward kept
  - card 12: the exit codes match `modes.go:364-388`, including `exitBinary` for the executable lookup (`modes.go:378-381`), and `exitUsage` stays at its site
  - card 3: `missingDirRefusal` names `lym config drift --set … from the prime`, then a resume
  - card 29: the `errBeamHoldsLandings` way forward is unchanged
  - card 34: a stale-figures rerun after a later change
- **No progress:** card 3's unreadable-parent path (finding 1), card 1's refused run (finding 2), card 34's `done: false` (finding 3).

**Tool calls**
- Grep of farmserve production and test files for package-level names matching card 8's moved helpers, plus `runProbeMode`'s body. My context lacked both the declarations and the mode code. No collision found; the exit mapping matches card 12.
- Grep of farmserve's internal test files for the same helper names. The exploration had not listed per-file declarations. No collision found.
- List of the `farmserve_test` package files and a grep for uses of moved serve helpers outside `serve_test.go` and `ramroot_integration_linux_test.go`. This checked card 8's "one other user" claim. No other user found.
- Grep of `serve_test.go`, `ramroot_integration_linux_test.go` and `listenerdial_linux_test.go` for `starthost_test.go`'s external helpers. This checked whether the package-clause switches in cards 8 and 14 cut off a helper. None is used.
