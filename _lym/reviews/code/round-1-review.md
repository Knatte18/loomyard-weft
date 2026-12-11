---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: consistency
    origin: lens:code-affected-set
    location: docs/research/bug-hunt-runs.md:7
    summary: The diff fixes two notes the bug-hunt-runs study filed, yet the study's preamble and index entry still say nothing has acted on it, against PATTERN-research-preamble.
    fix: "In docs/research/bug-hunt-runs.md keep `status: open`, since most of the study's notes still stand, and rewrite the `outcome` value to open with `open;` and then name what acted on it, for example `open; arbiter-attempt-torn-record and decision-record-inplace-write are fixed, the arbiter records and the decision record now written through an atomic replace; the other notes stand.` In docs/research/README.md, change the bug-hunt-runs entry's `Outcome:` line, the one under `- [bug-hunt-runs](bug-hunt-runs.md)`, to the same text. Leave the rest of the report as it is. cmd/lym/researchpreamble_test.go checks that the index outcome agrees with the report's status."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/loomengine/arbiter_test.go#TestArbiterAttempts
    summary: "Both new tests rename a file over a target that the test holds open, which fails on Windows: Go opens files there without FILE_SHARE_DELETE, and the repository builds and tests for Windows."
    fix: "In the subtest of TestArbiterAttempts added by the diff, drop the os.Open reader and the json decode of it. Take `before, err := os.Stat(<attempt.json path>)` after the first WriteArbiterAttempt and `after` after the extended write, and assert `!os.SameFile(before, after)` with the message `WriteArbiterAttempt rewrote attempt.json in place; want a new file swapped in`. Keep the ReadArbiterAttempt deadline check. Rename the subtest to `a rewrite swaps in a new attempt.json and reads back the new deadline`, and add one line to TestArbiterAttempts' doc comment saying that it pins that a rewrite replaces attempt.json with a new file. Make the same change in internal/loomcli/decision_test.go TestRestoreRecordReplacesTheFileWhole: stat before and after restoreRecord, assert `!os.SameFile`, keep the os.ReadFile content check, drop the `io` import, and reword the doc comment to say only that restoring swaps in a new file. An in-place os.WriteFile keeps the inode on Linux, so SameFile reports true and both tests still fail on a revert. Unverified: a run on Windows, where os.SameFile compares the volume serial and file index."
  - id: F3
    severity: LOW
    class: decision
    origin: handler
    location: internal/loomcli/decision.go:1797
    summary: No test reaches the writeRecord closure newDecisionDeps wires, so a revert of the replace verb's record write to a truncating os.WriteFile passes every test.
    fix: "The replace verb's tests run on decisionFake (internal/loomcli/decisionreplace_test.go), and no test calls newDecisionDeps on the replace path. The only test-reached caller, recordAheadAlignEntries in aheadwiring.go, drives the add verb, which never calls writeRecord. Two choices for the run's parent: accept the gap with a `No test seam` entry in the decision record, since the closure is one line that calls the helper restoreRecord's test already pins; or have the fixer add one tier1 row that drives `lym loom decision replace` against a hubforge hub and asserts, with os.SameFile on a stat before and after, that the record file was swapped rather than rewritten. Unverified: whether an existing tier1 replace-verb fixture exists to hold that row."
---

### [BLOCKING] The bug-hunt-runs study is acted on but its preamble and index entry are unchanged

**Location:** `docs/research/bug-hunt-runs.md:7`, `docs/research/README.md:400`

**Issue:** The study files both faults this diff fixes, `arbiter-attempt-torn-record` at line 41 and `decision-record-inplace-write` at line 45.
Its preamble still reads `status: open` with the outcome "open; nothing has yet acted on the study.", and the index entry has the same outcome.
`PATTERN-research-preamble` says: "A change that acts on a study, declines it or replaces it updates the report's preamble and its index entry in the same change".
A listed constraint that the diff violates is BLOCKING.

### [MEDIUM] The new replace-whole tests fail on Windows

**Location:** `internal/loomengine/arbiter_test.go#TestArbiterAttempts`, `internal/loomcli/decision_test.go#TestRestoreRecordReplacesTheFileWhole`

**Issue:** Each test opens the record, then renames a new file over it through `fsx.AtomicWriteBytes`.
On Windows, Go opens files with `FILE_SHARE_READ | FILE_SHARE_WRITE` only (`syscall_windows.go:395`), so `MoveFileEx` over the open file fails with a sharing violation.
The repository ships Windows code and skips tests by `runtime.GOOS` elsewhere, for example `internal/sheddriver/drive_test.go:962`.
Neither new test has a guard or a build constraint.
On Linux both tests catch a revert to `os.WriteFile`.
An inode comparison keeps that catch and drops the open handle.

### [LOW] The replace verb's real record write is reached by no test

**Location:** `internal/loomcli/decision.go:1797`

**Issue:** Focus entry 4 asks which changed write path each new test would catch.
The arbiter subtest catches `writeArbiterJSON`, which all three arbiter records go through.
`TestRestoreRecordReplacesTheFileWhole` catches `restoreRecord`.
No test catches the `writeRecord` closure in `newDecisionDeps`.
The replace tests use `decisionFake`, whose own `writeRecord` stands in for it.
Adding the missing coverage needs a hub fixture or a recorded gap, which is the parent's call.

## Focus entries

1. Permission bits.
   `os.CreateTemp` makes the file `0600`.
   The replaced `os.WriteFile(..., 0o644)` made a new file `0644` under the umask and kept the mode of an existing one, so a rewrite now turns a `0644` record into `0600`.
   Every reader runs as the same user and reads by path.
   Git tracks only the exec bit, so the status, drift and commit checks see no change.
   No test asserts `Mode()` or `Perm()` on these files.
   The sibling `sheddriver/recordjson.go` and every other `AtomicWriteBytes` caller already leave `0600`.
   Not a defect.
2. A leftover `.tmp-` file after a kill between `CreateTemp` and `Rename`.
   The attempt directories sit under the tracked run directory, so `DriverRecordsRel` stages them wholesale and a leftover would be committed.
   `ListArbiterAttempts` reads only subdirectories of the arbiter root, and `ReadArbiterAttempt` reads only `attempt.json`, so a leftover breaks no read.
   The marker sits under `.lym`, which is ignored.
   The decision record's replace commit is path-scoped to `record.rel`, and the discussion commit's `removeTornFiles` clears leftovers there.
   The amendment record's directory is staged by the status commit, so a leftover could be committed there too.
   The tackler records share the same exposure through `writeRecordJSON`.
   The Goal requires `fsx.AtomicWriteBytes`, and a stray temp file in a records commit loses no data.
   Not a defect of this diff.
3. Consumers relying on an in-place rewrite.
   Nothing in the touched packages watches, locks, links or holds a handle on `attempt.json`, `envelope.json`, the marker, the decision record or the amendment record.
   fswatch is not used on them, and the decision lock is a separate lock file from `lock.TrackedFileLockPath`.
   Every reader opens the file by path for each read.
   Not a defect.
4. Test reach: settled in F3, with the Windows issue in F2.
   Both test names claim a reader holding the file keeps the prior text, which holds on Linux and is what F2 rewords.

## Rejected

- On Windows, a writer now fails while a reader holds the record open (code-correctness lens, finding 2): this comes from the `fsx.AtomicWriteBytes` route the Goal mandates and is shared by every caller of the helper, so it is no finding against this diff.
- Merge danger: `two-way` with blast radius `loom` holds. The diff changes no record format, setting, deletion or push, and every reader of the changed records is a loom or shed path of a run.
- The `decisionParentUnresolved` doc fold: forced by the `decision.go` entry in the file-length ratchet (`cmd/lym/filelength_test.go:44`, 2154 lines), with no change in meaning.
