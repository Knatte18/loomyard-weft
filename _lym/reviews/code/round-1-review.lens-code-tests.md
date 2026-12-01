```yaml
lens: code-tests
outcome: reported
```

Lens code-tests: for each behaviour the diff adds or changes, name the test step that fails if it breaks.

**Per behaviour: the test that pins it, or none**

Every step below is in `TestSessionNameDrift_FollowsAGrowingTranscript` unless another test is named.

1. **Reading only the appended bytes (seek to the kept offset).** Pinned by step "bytes already read are not read again" (`sessionname_test.go:136`). It rewrites the last title in place to `tst:slug:WORKER`. A whole read would report drift `true`; the test expects `false`.
2. **`decodeTranscriptLines` counts only terminated lines as consumed.**
   - If it also counted an unterminated line, step "terminated last name stays read" (`:134`) would read only `"\n"`, return `want` and fail.
   - If it counted nothing, every check would be a whole read and step `:136` would fail.
3. **An unterminated last name counts toward the answer.** Pinned by step "unterminated last name is read" (`:133`).
4. **An unterminated title is not folded into `scan.title`** (the `if terminated` guard, `sessionname.go:151`). **Not pinned.** If the guard is removed, every step still passes: step `:134` re-reads the completed line and gets the same title.
5. **The different-file check** (`!os.SameFile`, `sessionname.go:172`). **Not pinned.** Step "replaced file is read from its start" (`:137`) also changes the first 256 bytes (`"old"` becomes `"renamed"`), so the head comparison resets the scan even without `SameFile`.
6. **The shorter-file check** (`info.Size() < scan.offset`, `sessionname.go:172`). **Not pinned.** At step "shrunk file is read from its start" (`:138`) the file is 52 bytes and the kept head is 256 bytes. `ReadAt` in `continuesIn` (`sessionname.go:176`) returns `io.EOF`, and `continuesIn` answers false whether or not the size check exists.
7. **The head comparison** (`sessionname.go:175-179`). **Pinned only on file systems that reuse a freed inode number at once.**
   - Step `:137` does `os.Remove` then `os.WriteFile`. When the new file gets a fresh inode, `SameFile` already resets the scan.
   - Step `:138` shrinks the file, so the size check (and the head `ReadAt` EOF) already reset it.
   - No step changes the head under the same inode with a size ≥ the kept offset. An in-place `os.WriteFile` of a longer file whose head differs would be such a step.
8. **The kept head grows while the transcript is under 256 bytes** (`sessionname.go:159-165`). **Not pinned.** The test's first file is about 413 bytes, so the head is taken once at its full 256 bytes. The short-head-then-grown path never runs.
9. **A nil `nameScans` reads the whole transcript on every check** (`load` and `store` nil branches, `sessionname.go:184`, `:194`). **Not pinned.** No test calls `SessionNameDrift` on a `Claude` built without a constructor.
10. **A missing transcript is still reported as not-exist.** Pinned by `TestSessionNameDrift_MissingTranscriptReportsNoneAndLogs`.
11. **A read error still propagates.** Pinned by `TestSessionNameDrift_UnreadableTranscriptReportsNoneAndLogs`. Opening a directory succeeds; `ReadString` fails, and `decodeTranscriptLines` returns that error.
12. **`forEachTranscriptLine` is unchanged for its other callers, unterminated last line included.** Pinned by `audit_streaming_test.go:115` (`oversized_line_last_and_unterminated`) and `TestAuditForkTranscript_UnterminatedFinalLineStillCounted` (`audit_streaming_test.go:143`).

**Findings**

1. **MEDIUM, design**, `internal/shuttleengine/claudeengine/sessionname_test.go:137-138`. The checks that decide whether to read from the start are not each pinned.
   - The different-file and shorter-file checks have no step that fails without them.
   - The head comparison fails only on a file system that reuses inode numbers.
   - The cause is that each reset step trips more than one check:
     - Step `:137` changes both the inode and the head.
     - Step `:138` shrinks the file below the 256-byte head, so `ReadAt` returns EOF.
   - Fix: give each check a step that only it catches.
     - A different file with the same head, larger than the kept offset (e.g. a copy renamed into place): pins `SameFile`.
     - An in-place rewrite to a longer file with a different head: pins the head comparison.
     - An in-place shrink that stays above 256 bytes but below the offset: pins the size check.
   - Evidence: `sessionname.go:172-179`, `sessionname_test.go:107-123`, `:137-138`.
2. **LOW, design**, `internal/shuttleengine/claudeengine/sessionname_test.go:133-134`. No step fails if an unterminated title is folded into the kept scan.
   - Folding matters when a line parses before its newline arrives and more bytes follow before the newline. The completed line then no longer parses, so a whole read keeps the earlier title.
   - Fix: append a parseable unterminated title, then append trailing garbage plus `"\n"`, and expect the earlier name.
   - Evidence: `sessionname.go:150-153`, `sessionname_test.go:133-134`.
3. **LOW, design**, `internal/shuttleengine/claudeengine/sessionname_test.go:72`. The path where the head grows while the transcript is under 256 bytes is never run.
   - The fixture starts at about 413 bytes, so the head is always taken whole at once.
   - Fix: start the transcript under 256 bytes, grow it past 256, then rewrite the bytes between the first head and 256 under the same inode.
   - Evidence: `sessionname.go:159-165`, `sessionname_test.go:75-76`.
4. **LOW, design**, `internal/shuttleengine/claudeengine/sessionname.go:124`. The documented behaviour "a nil receiver keeps no scans and reads the whole transcript every time" has no test.
   - The same behaviour appears in the `nameScans` field comment (`claudeengine.go`, field comment) and the change description.
   - Evidence: `sessionname.go:183-186`, `:193-196`. The only zero `Claude` in tests is `shuttleengines_test.go:346`, which calls `InstructionFiles` only.

Tool calls:
1. Grepped `pattern/PATTERN-test-speed.md` for its parallel rule and the claudeengine tests for unterminated-line coverage. My context held neither the background file nor the audit tests that pin `forEachTranscriptLine`'s unchanged behaviour.
