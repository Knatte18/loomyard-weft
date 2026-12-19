# Card 3 — drift-step-rules

**Create:**
- `internal/driftengine/backuprule.go`
- `internal/driftengine/steprules_test.go`
- `plan:internal/driftengine#backupFacts` -> `type backupFacts struct`
- `plan:internal/driftengine#backupNumber` -> `func backupNumber(f backupFacts) int`
- `plan:internal/driftengine#TestStepRules` -> `func TestStepRules(t *testing.T)`

**Edit:**
- `internal/driftengine#nextFreeBackup`

**Uses:**
- `internal/driftengine/doc.go`
- `internal/driftengine#backUpBaseline`
- `internal/driftengine#metaDirFor`
- `internal/driftengine#missingDirRefusal`
- `internal/driftengine#runStep`
- `internal/driftengine#CheckDirs`

**After:**
- `2-drift-rig`

**Intent:**
Move the capture's backup numbering into a pure function (D2) and table the step-dir rule the capture and compare paths share.

- `backupFacts` holds the baseline directory's base name and the names its parent directory holds.
  `backupNumber` returns the lowest `n` of 1 or more for which the parent holds neither `<base>.<n>` nor `<base>.<n>.meta`, the name `metaDirFor` gives the backup's metadata directory.
  It lives in the new production file `internal/driftengine/backuprule.go`.
- `nextFreeBackup` keeps its signature: it reads the parent's names with one `os.ReadDir`, fills `backupFacts` and joins `<base>.<n>` onto the parent.
  When that read fails, as for a parent that can be searched but not listed, it keeps today's per-candidate `os.Lstat` probe, an error other than not-exist counting as taken, so the backup chosen is today's in every state.
  `backUpBaseline` keeps every rename, rollback and error at its site.
- The step-dir rule moves no function: its resolution is `gateslot.ResolveCommandDir` in `internal/gateslot`, a lower package's pure rule (D5), and drift's own part, `missingDirRefusal`, is already an unexported pure function `runStep` calls, whose `tier0` table is the second table of `TestStepRules` below.
  `TestCheckDirs` takes no new rows: an absolute or a joined relative dir there would only re-check `gateslot`'s resolution, which D5 deletes, and `CheckDirs` answers only nil or a refusal, so no row could see where a dir resolved.
  `TestRunCapture`'s dir table and `TestRunCompare`'s relative-dir case go to one wiring row each in card 6.
- `TestStepRules`, in the new `tier0` file `internal/driftengine/steprules_test.go`, is two tables:
  backup numbers over `backupFacts` rows (no backup yet gives 1; `.1` taken gives 2; a taken `.1.meta` alone gives 2; a gap at `.2` with `.1` and `.3` taken gives 2; another base's numbers taken change nothing),
  and `missingDirRefusal` per site, asserting the config key the refusal names and the verbs it gives: `lym drift capture and lym loom resume` for the capture site, `lym loom resume` for the compare site.
  The expected numbers and keys are literals.
  No `tier0` test of the package covers backup numbering or the refusal per site today; `TestRunCapture` reaches the numbering only through a spawned capture (`tier1`), which keeps one backup row as wiring in card 6.

Bound: `backupNumber` holds no wait, sleep, lock or spawn and assigns no deps field.
`backuprule.go` is a new file well under the 1000-line cap; `capture.go` is not ratchet-listed, and no file `cmd/lym/daemonwakeups_test.go` lists changes.
`TestStepRules` adds under 0.1 seconds to one `tier0` run.

**ImpactSummary:** One production helper changes body inside `internal/driftengine`, its one caller `backUpBaseline` untouched; one new production file and one new test file, no cross-package effect.
